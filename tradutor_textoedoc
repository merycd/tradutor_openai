pip install requests python-docx

# importacao de bibliotecas

import requests
from docx import Document
import os # para trabalhar com uma sessao de cliente

# configuracoes para conexao aos servicos na azure
subscription_key = "YOUR_AZURE_KEY"
endpoint = 'https://api.cognitive.microsofttranslator.com'
location = 'eastus'


# criando a funcao de traducao de texto 
def tradutor (text, target_language):
    path = '/translate'
    constructed_url = endpoint + path

    headers = {
        'Ocp-Apim-Subscription-Key': subscription_key,
        'Ocp-Apim-Subscription-Region': location,
        'Content-type': 'application/json',
        'X-ClientTraceId': str(os.urandom(16))
    }

    body = [{
        'text': text
    }]

    params = {
        'api-version': '3.0',
        'from': 'en', # de qual idioma
        'to': [target_language] # para qual idioma
    }

    request = requests.post(constructed_url, params=params, headers=headers, json=body)
    response = request.json()
    #print(response) # Imprimir resposta para diagnosticar erros

# testando o código

tradutor("Oh Love is just a history that they may prove And when youre gone Ill tell them my religions", "pt")

# criando função para tradução de documentos

def traduzir_documentos(path):
  document = Document(path)
  full_text = []
  idioma_destino = "pt" # para qual idioma
  for para in document.paragraphs:
    traduzido = tradutor(para.text, idioma_destino)
    full_text.append(traduzido)

 # return full_text # para retornar a traduçao na tela

 # continuando a funcao para que ela crie um documento com a traduçao

  documento_traduzido = Document()
  for frase in full_text:
    documento_traduzido.add_paragraph(frase)

  documento = path.replace("docx",f"_{idioma_destino}.docx")
  documento_traduzido.save(documento)
  return documento


# testando a funcao
input_file = '/content/teste.docx'
traduzir_documentos(input_file)

    return response[0]["translations"][0]["text"]
