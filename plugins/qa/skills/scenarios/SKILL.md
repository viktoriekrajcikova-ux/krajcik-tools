---
name: scenarios
description: Vytvoří testovací scénáře ze zadání nebo popisu funkce. Použij, když uživatel chce testovací scénáře, test cases nebo akceptační testy.
argument-hint: "<soubor se zadáním nebo text>"
---
Zadání: $ARGUMENTS

1. Pokud je zadání soubor, přečti ho. Pokud chybí, zeptej se na něj.
2. Pokud je něco nejasné, polož nejvýš 3 otázky. Nic si nevymýšlej.
3. Napiš scénáře pro běžné použití, chybné vstupy a krajní případy.
4. Každý scénář zapiš takto:

   ## S1 Název scénáře
   1. Co má tester udělat.
      Expected: co se má stát.

5. Místo hesel piš {{USER}} a {{PASSWORD}}.
6. Ulož výsledek do docs/scenarios.md. Pokud soubor existuje, nejdřív se zeptej.
7. Nakonec vypiš počet scénářů a co v zadání chybělo. Připomeň, že scénáře jdou spustit přes `/qa:run docs/scenarios.md <url>`.
