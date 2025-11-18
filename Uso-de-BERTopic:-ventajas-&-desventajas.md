**Sin BERTopic**
El modelado semántico se basa en frecuencia de palabras (TF-IDF).
La indexación se limita a palabras clave exactas.
No extrae campos ni relaciones, sólo temas. Para CBR se necesita ontología + extractor (regex/NER/LLM) para poblar los campos.

**Con BERTopic**
El modelado semántico utiliza embeddings de BERT para entender contexto y significado.
Produce clústeres de conceptos.
Automatiza la indexación semántica de los papers.
Mejora la precisión del CBR al convertir el análisis de palabras clave en un análisis de significado contextual.