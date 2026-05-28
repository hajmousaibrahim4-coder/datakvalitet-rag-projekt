# Del 1 – RAG-system för datakvalitet

Detta är projekt-delen i kunskapskontrollen Datakvalitet. Projektet bygger en enkel RAG-applikation med kläddata i CSV-format.

## Projektets innehåll

- `data/kladprodukter_original.csv` – originaldata med datakvalitetsproblem
- `data/kladprodukter_cleaned.csv` – städad data
- `notebooks/01_preprocessing_datakvalitet.ipynb` – analys, städning och transformering
- `notebooks/02_rag_applikation_langchain.ipynb` – RAG-applikation med LangChain
- `requirements.txt` – alla paket som behövs
- `.env.example` – exempel på var API-nyckel ska ligga
- `.gitignore` – stoppar `.env` och vektordatabas från att laddas upp

## Så kör man projektet

1. Öppna projektet i Visual Studio Code.
2. Skapa en virtuell miljö:
   ```bash
   python -m venv .venv
   ```
3. Aktivera miljön:
   ```bash
   source .venv/bin/activate
   ```
   På Windows:
   ```bash
   .venv\Scripts\activate
   ```
4. Installera paketen:
   ```bash
   pip install -r requirements.txt
   ```
5. Skapa en fil som heter `.env` och skriv in din API-nyckel:
   ```bash
   OPENAI_API_KEY=din_api_nyckel_här
   ```
6. Kör först notebook 1 och sedan notebook 2.

## Exempelfrågor till RAG-systemet

- Vilken jacka passar bäst för regn?
- Vilka produkter är gjorda av bomull?
- Vilken produkt har högst betyg?
- Finns det bekväma skor för träning?
- Vilka produkter finns i svart färg?

## Viktigt

Ladda inte upp `.env` till GitHub eftersom den innehåller API-nyckel.
