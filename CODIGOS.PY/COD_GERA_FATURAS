from faker import Faker
from fpdf import FPDF
import random
import os
import re

#dados em portugues
fake = Faker('pt_BR')

#cria uma pasta 
pasta_destino = r"C:\Users\josem\OneDrive\Documentos\Faculdade\Cursos Extracurriculares\PROJETOS\PROJETO1_NOTAS_FISCAIS\FATURAS_PDF"
if not os.path.exists(pasta_destino):
    os.makedirs(pasta_destino)

#incremento para memoria
arquivos_existentes = [f for f in os.listdir(pasta_destino) if f.endswith('.pdf')]

numeros_ja_usados = []
for arquivo in arquivos_existentes:
    #procurando pdfs
    numeros_encontrados = re.findall(r'\d+', arquivo)
    if numeros_encontrados:
        numeros_ja_usados.append(int(numeros_encontrados[0]))

#da lista ve o mair, se não é zero
ultimo_numero = max(numeros_ja_usados) if numeros_ja_usados else 0

print(f"A última fatura gerada foi a de número: {ultimo_numero}")

#nwe faturas
quantidade_novas_faturas = 20  

# O loop agora começa do ultimo + 1
inicio = ultimo_numero + 1
fim = ultimo_numero + quantidade_novas_faturas + 1

for i in range(inicio, fim):
    
    #novo pdf
    pdf = FPDF()
    pdf.add_page()
    pdf.set_font("Arial", size=12)
    
    #gerando dados
    empresa = fake.company()
    #gera uma data 
    data_emissao = fake.date_between(start_date='-1y', end_date='today').strftime("%d/%m/%Y")
    descricao = fake.catch_phrase() #frase de efeito 
    
    #gera valor entre 100 e 5000 
    valor_num = round(random.uniform(100.0, 5000.0), 2)
    valor_str = f"{valor_num:,.2f}".replace(",", "X").replace(".", ",").replace("X", ".")
    
    pdf.cell(200, 10, txt="DOCUMENTO AUXILIAR DE NOTA FISCAL", ln=True, align='C')
    pdf.cell(200, 10, txt="-"*50, ln=True, align='C')
    pdf.cell(200, 10, txt=f"Empresa: {empresa}", ln=True)
    pdf.cell(200, 10, txt=f"Data de Emissão: {data_emissao}", ln=True)
    pdf.cell(200, 10, txt=f"Descrição: {descricao}", ln=True)
    pdf.cell(200, 10, txt=f"Valor Total: R$ {valor_str}", ln=True)
    pdf.cell(200, 10, txt="-"*50, ln=True, align='C')
    pdf.cell(200, 10, txt="Obrigado por fazer negócios conosco!", ln=True)
    
    #nome ex:000.fatura.pdf
    nome_arquivo = f"fatura_{i:03d}.pdf"
    caminho_completo = os.path.join(pasta_destino, nome_arquivo)
    pdf.output(caminho_completo)

print(f"Sucesso! {quantidade_novas_faturas} faturas geradas na pasta '{pasta_destino}'.")