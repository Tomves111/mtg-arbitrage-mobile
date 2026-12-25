MTG Arbitrage 2.0 – preview branch

Nová verze je izolovaná ve složce v2/ a nemaže ani nemění původní index.html.

Použití:
- Otevři v2/index.html přes GitHub Pages nebo lokální náhled.
- Import nabídek: CSV se sloupci card_name (nebo český ekvivalent), buy_price_eur (nebo Nákupní cena), volitelně shipping_eur, expected_sell_eur.
- Cenový CSV: sloupce name/card_name a price/trend price.
- CSV parser automaticky rozpoznává čárku/středník, uvozovky, UTF-8 BOM a desetinnou čárku.

Omezení:
- Neobsahuje přímé živé API Cardmarketu ani automatické stahování cen. Cenový seznam musí uživatel získat a importovat; Cardmarket API přístup není předpokládán.
- Párování cen je podle normalizovaného názvu karty. Před obchodem ověř edici, jazyk, stav a foil.
- Žádné automatické nákupy/prodeje. Výsledky jsou pouze odhady.
