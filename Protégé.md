1. **Creación de la Ontología:** Es el entorno gráfico donde defines formalmente el conocimiento sobre el Mantenimiento Predictivo (PdM). Esto incluye:
> * Clases: Conceptos principales (Motor, SensorDeVibración, Fallo, Requisito).
> * Propiedades de Objeto - Relaciones: Cómo se conectan las clases (un Motor tiene un SensorDeVibración).
> * Propiedades de Datos (Atributos): Valores asociados (la VelocidadDeRotación de un Motor).

2. **Estandarización de Vocabulario:** Asegura que todos los términos para un caso de CBR (Problema + Solución) estén estructurados y sean unívocos, resolviendo ambigüedades semánticas.

3. **Integración con CBR:** La estructura de la Ontología que se define en Protégé (guardada en formato OWL)
> * Cálculo de Similitud Semántica: Permitirle al motor de CBR calcular la distancia entre dos conceptos (qué tan parecido es un RequisitoDeDisponibilidad a un RequisitoDeMantenibilidad en la jerarquía definida).