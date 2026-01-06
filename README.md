# 📄 OCR-PDF: Extrator de Texto e Tabelas

Ferramenta para extrair texto e tabelas de documentos PDF usando **Docling**, biblioteca open-source da IBM Research com capacidades avançadas de IA.

## ✨ Funcionalidades

- **Extração de Texto**: Converte PDFs para Markdown preservando a estrutura
- **Extração de Tabelas**: Identifica e exporta tabelas para CSV usando IA (TableFormer)
- **Exportação JSON**: Estrutura completa do documento em formato estruturado
- **OCR Opcional**: Suporte para documentos digitalizados/escaneados

## 📋 Requisitos

- Python 3.9 ou superior
- ~2GB de espaço em disco (para modelos de IA)

## 🚀 Instalação

### 1. Clone o repositório

```bash
git clone <url-do-repositorio>
cd ocr-pdf
```

### 2. Crie e ative o ambiente virtual

```bash
# Criar
python3 -m venv venv

# Ativar (Linux/macOS)
source venv/bin/activate

# Ativar (Windows)
venv\Scripts\activate
```

### 3. Instale as dependências

```bash
pip install -r requirements.txt
```

> ⚠️ **Nota**: A primeira instalação pode demorar alguns minutos devido ao download dos modelos de IA.

## 📖 Uso

### Comando Básico

```bash
python src/pdf_extractor.py <arquivo.pdf>
```

### Exemplos

```bash
# Extrair de um PDF
python src/pdf_extractor.py documento.pdf

# Especificar diretório de saída
python src/pdf_extractor.py documento.pdf ./meus_resultados
```

### Saída

Os arquivos são salvos na pasta `output/` (ou no diretório especificado):

```
output/
├── markdown/
│   └── documento.md      # Texto extraído em Markdown
├── json/
│   └── documento.json    # Estrutura completa do documento
└── tables/
    ├── documento_table_1.csv
    └── documento_table_2.csv  # Tabelas encontradas
```

## 🔧 Uso Programático

```python
from src.pdf_extractor import extract_pdf

# Extrair PDF
doc = extract_pdf("meu_arquivo.pdf", output_dir="resultados")

# Acessar dados diretamente
print(doc.export_to_markdown())  # Texto
print(len(doc.tables))           # Número de tabelas
```

## 📁 Estrutura do Projeto

```
ocr-pdf/
├── src/
│   └── pdf_extractor.py   # Script principal
├── output/                 # Arquivos gerados (gitignored)
│   ├── markdown/
│   ├── json/
│   └── tables/
├── requirements.txt        # Dependências Python
├── .gitignore
└── README.md
```

## 🛠️ Dependências

| Pacote | Descrição |
|--------|-----------|
| `docling` | Biblioteca IBM para parsing de documentos |
| `pandas` | Manipulação de dados tabulares |

## 📚 Sobre o Docling

[Docling](https://github.com/DS4SD/docling) é uma biblioteca desenvolvida pela IBM Research que utiliza modelos de IA para:

- Entender layouts complexos de documentos
- Preservar ordem de leitura
- Extrair tabelas com estrutura (linhas, colunas, headers)
- Processar múltiplos formatos (PDF, DOCX, HTML, PPTX)

## 📝 Licença

MIT License

---

**Desenvolvido com** 🤖 **Docling + Python**
