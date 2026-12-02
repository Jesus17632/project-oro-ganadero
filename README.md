# Oro Ganadero — Clasificación On-Device.

Aplicación nativa para iOS desarrollada en **SwiftUI** orientada a la valorización de estiércol. El sistema combina visión por computadora (**Apple Vision** + **CoreImage**) y modelos de lenguaje en el dispositivo (**Apple Intelligence / Foundation Models**) para estimar humedad, volumen y aptitud orgánica de pilas de estiércol en tiempo real, conectando a productores ganaderos con compradores y plantas de tratamiento.

---

## Arquitectura del Sistema

El flujo de captura, inferencia y publicación se estructura en cuatro capas desacopladas bajo el patrón **MVVM** con observación nativa (`@Observable`) y persistencia local en **SwiftData**:

1. **Captura en Vivo y Estabilización Espacial (`CapturaViewModel.swift`, `CameraPicker.swift`)**
   - Gestiona una sesión `AVCaptureSession` (preset `.high`) en una cola dedicada (`resiapp.camera.session`) con muestreo limitado a ~2 FPS (`0.5 s` entre cuadros), además de soportar selección desde galería mediante `GalleryPicker` (`UIImagePickerController`).
   - Implementa una máquina de estados explícita (`CapturaState`: `.requestingPermission`, `.denied`, `.scanning`, `.locking`, `.analyzing`, `.result`, `.error`).
   - **Auto Lock-On:** Evalúa cada cuadro con `ManureDetector.detect(in: pixelBuffer)`. Cuando detecta materia orgánica con confianza $\ge 0.45$ y estabilidad espacial en la caja delimitadora (desplazamiento del centroide $< 0.15$ en coordenadas normalizadas durante $\ge 1.2\text{ s}$), congela el cuadro (`450 ms`) y dispara la clasificación profunda.

2. **Extracción de Características Visuales (`VisionFeatureExtractor.swift`)**
   - Ejecuta `VNClassifyImageRequest` para extraer hasta 8 etiquetas semánticas con confianza $> 0.20$.
   - Calcula el color dominante mediante el filtro `CIAreaAverage` reducido a un mapa de bits RGBA8 de $1 \times 1$ píxel, clasificando luminosidad (`muy oscuro` $< 60$, `oscuro` `60..<110`, `medio` `110..<170`, `claro` `170..<220`, `muy claro` $\ge 220$) y tonalidad (`marrón/anaranjado`, `gris`, etc.), junto con resolución y relación de aspecto.

3. **Inferencia On-Device (`AppleIntelligenceClassifier.swift`)**
   - Verifica la disponibilidad de `SystemLanguageModel.default` manejando estados de incompatibilidad de hardware (`.deviceNotEligible`), desactivación (`.appleIntelligenceNotEnabled`) o descarga pendiente (`.modelNotReady`).
   - Utiliza `LanguageModelSession` con generación estructurada (`session.respond(to: prompt, generating: ManureClassification.self)`) bajo reglas agronómicas específicas:
     - **Humedad (`humedadPct`):** Fresco/reciente ($< 48\text{ h}$, marrón muy oscuro y brillante) $\rightarrow 75\text{–}85\%$; semicompostado ($1\text{–}4\text{ semanas}$, marrón medio mate) $\rightarrow 45\text{–}65\%$; maduro/seco ($> 1\text{ mes}$, claro/grisáceo y quebradizo) $\rightarrow 15\text{–}35\%$.
     - **Volumen (`volumenEstimadoM3`):** Estimación conservadora acotada entre $0.5\text{ m}^3$ (carretilla) y $8.0\text{ m}^3$ (montón grande).
     - **Aptitud (`esApto`):** Descarta (`false`) muestras con etiquetas de plástico, metal, escombros o ausencia de materia orgánica con confianza $> 0.40$.

4. **Persistencia, Geolocalización y Reportes (`BuyerProfile.swift`, `ReporteProductor.swift`)**
   - Almacena las capturas en disco local (JPEG con calidad `0.85` en `Documents`) y registra entidades `ManurePile` en **SwiftData** con coordenadas `CoreLocation` y estado de sincronización (`.pendingAnalysis` $\rightarrow$ `.available` al publicar).
   - Modela perfiles de compradores (`BuyerProfile`) y genera snapshots analíticos de 30 días para el productor (`ReporteProductor`), incluyendo volumen acumulado, matches confirmados/propuestos, ingreso estimado (referencia de mercado ~$45 MXN/m³) y exportación de PDF mediante `@Attribute(.externalStorage)`.

---

## Concurrencia y Optimización de Rendimiento

- **Reutilización de `CIContext` en GPU:** `CapturaViewModel` y `VisionFeatureExtractor` declaran un `static let ciContext` con renderizado por hardware (`.useSoftwareRenderer: false`), eliminando la reinstanciación de Metal por cuadro y previniendo picos de memoria (OOM).
- **Timeout por Carrera Asíncrona (`withThrowingTaskGroup`):** `AppleIntelligenceClassifier` compite la inferencia de `FoundationModels` contra un temporizador de `20 s`, cancelando la tarea perdedora y evitando bloqueos indefinidos en la carga inicial del modelo.
- **Aislamiento por Épocas y Watchdog:** El pipeline de cámara emplea contadores monotónicos (`scanningEpoch`), liberación garantizada mediante `defer` sobre `isAnalyzingFrame` y un watchdog de `3.0 s` para recuperar el flujo ante cancelaciones silenciosas.

---

## Estructura de Módulos Analizados

| Archivo | Responsabilidad Principal | Frameworks Clave |
| :--- | :--- | :--- |
| `CapturaViewModel.swift` | Control de `AVCaptureSession`, debounce de detección, watchdog de cuadros y ciclo de vida de análisis/publicación. | `AVFoundation`, `SwiftData`, `CoreLocation`, `CoreVideo` |
| `VisionFeatureExtractor.swift` | Clasificación con Vision y extracción de color dominante promedio mediante `CIAreaAverage`. | `Vision`, `CoreImage`, `UIKit`, `os.log` |
| `AppleIntelligenceClassifier.swift` | Validación de disponibilidad de Apple Intelligence, prompt agronómico y generación estructurada con timeout. | `FoundationModels`, `os.log` |
| `CameraPicker.swift` | Adaptador `GalleryPicker` (`UIViewControllerRepresentable`) para análisis de imágenes desde fototeca. | `SwiftUI`, `UIKit` |
| `BuyerProfile.swift` | Modelo de datos persistente para compradores, ubicación geográfica y fotografía de perfil externa. | `SwiftData`, `Foundation` |
| `ReporteProductor.swift` | Modelo de métricas históricas (30 días), estimación de ingresos y almacenamiento binario de reportes PDF. | `SwiftData`, `Foundation` |

---

## Requisitos del Entorno

- **Plataforma:** iOS con soporte para **Apple Intelligence** (chip A17 Pro / serie M o superior) y **SwiftData**.
- **IDE:** Xcode con SDK compatible con `FoundationModels` y Swift Concurrency (`@MainActor`, `TaskGroup`).
- **Permisos requeridos (`Info.plist`):** `NSCameraUsageDescription`, `NSPhotoLibraryUsageDescription`, `NSLocationWhenInUseUsageDescription`.
