# ai-client

<div align="center">
  <img width="700" alt="AI Client screenshot" src="https://github.com/user-attachments/assets/a9d21500-d87d-44c9-957b-dfcf2c73a013" />
</div>

Self-hosted AI client with session graphs and a two-layer context setup as an alternative to probabilistic vector pipelines:
1. **Saved Queries**: Save search queries with custom context. The client automatically matches session titles with saved queries to inherit their context, cross-pollinating when titles match multiple queries.
2. **@Tagging**: Reference a saved query with `@query` in a message to inject its context into the next response.

## Quick Start
Make sure you have `Python` installed, then follow these steps:
1. Clone the repository
```bash
git clone https://github.com/leonardobagatin/ai-client.git
cd ai-client
cp .env.example .env
```
2. Create and activate a virtual environment (recommended)
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux
python3 -m venv venv
source venv/bin/activate
```
3. Install requirements.txt
```bash
pip install -r requirements.txt
```
Once that's done, open the `.env` file and add your details. The client works with both cloud APIs and local models.

To run, use the launcher script for your system:

- Windows = `ai-client.bat`
- Linux = `ai-client.sh`

## Usage
Other than saved queries and @tagging:
- **Saved query context:** click on an existing query pill to edit its associated context.
- **Persona:** drop your preferred system prompt in `persona.md`.

## License
This project is licensed under the [Apache 2.0 License](LICENSE).
