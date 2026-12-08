# Smart Basket AI — Home Project Intelligence

A 24-hour portfolio MVP demonstrating project-based shopping for a home-office setup.

## Run locally

```bash
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
streamlit run app.py
```

## Included in this MVP
- Two entry modes: build a project / complete a product (prototype flow)
- Synthetic home-office catalogue
- Style and dimension filtering
- Basic product recommendations
- Budget-aware basket
- Simplified space checks
- Editable basket and CSV export

## Important limitations
- Product catalogue is synthetic and is not bol.com inventory.
- The current MVP uses deterministic recommendation logic, not a production LLM.
- Dimension checks are simplified and do not constitute full room-layout validation.
- No bol.com API, checkout, stock, price or delivery integration exists.

## Next development steps
1. Add structured LLM requirement extraction with validation.
2. Add a real product relationship table and dependency rules.
3. Improve basket optimisation and test against labelled scenarios.
4. Add unit tests and recommendation evaluation.
5. Add a polished UI and demo deployment.
