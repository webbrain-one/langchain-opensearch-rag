

# Demos de Amazon OpenSearch y LangChain

## Antes de comenzar

- Asegúrate de tener Python y [streamlit](https://docs.streamlit.io/get-started/installation) instalados.
- Clona este repositorio

## Configuración de Amazon OpenSearch

Crea una colección de Amazon OpenSearch Serverless (selecciona el tipo **Vector search** y elige la opción **Easy create**) - [documentación](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-manage.html). 

![](images/collection.png)

Crea un índice con la siguiente configuración:

![](images/index.png)

## Cargar datos en OpenSearch

Descarga la [Carta a Accionistas de Amazon de 2022](https://s2.q4cdn.com/299287126/files/doc_financials/2023/ar/2022-Shareholder-Letter.pdf) y colócala en el mismo directorio.

Crea un archivo `.env` y proporciona la siguiente información sobre tu configuración de Amazon OpenSearch:

```bash
opensearch_index_name='<enter name>'
opensearch_url='<enter URL>'
engine='faiss'
vector_field='vector_field'
text_field='text'
metadata_field='metadata'
```

Asegúrate de haber [configurado Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/setting-up.html) para acceder desde tu máquina local. Además, necesitas acceso al modelo de embeddings `amazon.titan-embed-text-v1` y al modelo `anthropic.claude-v2` en Amazon Bedrock; [sigue estas instrucciones](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access.html) para obtener más detalles.

Cargar datos del PDF:

```bash
python3 -m venv myenv
source myenv/bin/activate
pip3 install -r requirements.txt

python3 load.py
```

> Verifica los datos en la colección de OpenSearch

## Ejecutar la aplicación de búsqueda semántica

```bash
streamlit run app_semantic_search.py --server.port 8080
```

Puedes hacer preguntas como:

```bash
What is Amazon's doing in the field of generative AI?
What were the key challenges Amazon faced in 2022?
What were some of the important investments and initiatives mentioned in the letter?
```

![](images/search_result.png)

## Ejecutar la aplicación RAG

En una terminal diferente:

```bash
source myenv/bin/activate
streamlit run app_rag.py --server.port 8081
```

Puedes hacer preguntas como:

```bash
What is Amazon's doing in the field of generative AI?
What were the key challenges Amazon faced in 2022?
What were some of the important investments and initiatives mentioned in the letter?
```

![](images/rag_result.png)
