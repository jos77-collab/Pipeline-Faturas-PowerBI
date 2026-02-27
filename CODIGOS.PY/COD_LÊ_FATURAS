import os
import re
import pdfplumber
import pandas as pd

#csminhos
pasta_origem = r"C:\Users\josem\OneDrive\Documentos\Faculdade\Cursos Extracurriculares\PROJETOS\PROJETO1_NOTAS_FISCAIS\FATURAS_PDF" 
nome_excel = r"C:\Users\josem\OneDrive\Documentos\Faculdade\Cursos Extracurriculares\PROJETOS\PROJETO1_NOTAS_FISCAIS\PLANILHA_EXCEL.XLSX\Faturas_Consolidadas.xlsx"

#vazios primeiro
dados_extraidos = [] 
arquivos_ja_processados = []

#olhadinha
if not os.path.exists(pasta_origem):
    print(f"ALERTA FATAL: A pasta '{pasta_origem}' não existe. Verifique o caminho!")
else:
    arquivos_pdf = [f for f in os.listdir(pasta_origem) if f.endswith('.pdf')]
    print(f"Radar: Encontrei {len(arquivos_pdf)} PDFs na pasta origem.")
    
    #br ser esperto né
    if os.path.exists(nome_excel):
        df_antigo = pd.read_excel(nome_excel)
        arquivos_ja_processados = df_antigo['Nome do Arquivo'].tolist()
        print(f"Memória: O Excel já possui {len(arquivos_ja_processados)} notas registradas.")
    else:
        df_antigo = pd.DataFrame()
        print("Primeira vez rodando! Nenhum Excel anterior encontrado.")

    #br olhar os novos né
    novos_arquivos = [f for f in arquivos_pdf if f not in arquivos_ja_processados]

    #br tá pegando
    if len(novos_arquivos) == 0:
        print("Descanso! Nenhuma nota nova para processar. O Excel está atualizado.")
    else:
        print(f"Trabalho a fazer! Extraindo dados de {len(novos_arquivos)} notas novas...")
        
        for arquivo in novos_arquivos:
            caminho_completo = os.path.join(pasta_origem, arquivo)
            
            with pdfplumber.open(caminho_completo) as pdf:
                texto = pdf.pages[0].extract_text()
                
                #filtro
                empresa_match = re.search(r'Empresa:\s*(.*)', texto)
                data_match = re.search(r'Data de Emissão:\s*(\d{2}/\d{2}/\d{4})', texto)
                valor_match = re.search(r'Valor Total:\s*R\$\s*(.*)', texto)
                
                if empresa_match and data_match and valor_match:
                    #guardando
                    dados_extraidos.append({
                        "Nome do Arquivo": arquivo,
                        "Empresa": empresa_match.group(1).strip(),
                        "Data de Emissão": data_match.group(1).strip(),
                        "Valor Total": valor_match.group(1).strip()
                    })

        #br limpar
        df_novo = pd.DataFrame(dados_extraidos)

        if df_novo.empty:
            print("Aviso: Consegui ler os PDFs, mas não encontrei o padrão de texto neles.")
        else:
            #numero em decimal né
            df_novo['Valor Total'] = df_novo['Valor Total'].str.replace('.', '', regex=False)
            df_novo['Valor Total'] = df_novo['Valor Total'].str.replace(',', '.', regex=False)
            df_novo['Valor Total'] = df_novo['Valor Total'].astype(float)

            #br tá salvando os novos dados
            df_final = pd.concat([df_antigo, df_novo], ignore_index=True)
            df_final.to_excel(nome_excel, index=False)
            
            print(f"Sucesso absoluto! {len(df_novo)} faturas novas foram adicionadas ao Excel.")