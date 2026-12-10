# Fábrica da lista do dia · Tipo de Viajante V4 (Itália do Norte)

Publica `https://odanielqueiroz.github.io/lielu-valores-tipo-viajante-v4/sugestoes_v4.json` (GitHub Pages, pasta `docs/`).

- Roda todo dia às 6h30 e 8h30 de Brasília (`.github/workflows/diario.yml`), depois da fábrica da V2 (5h).
- Baixa a lista da V2 (`lieluenzo.github.io/lielu-valores-tipo-viajante/sugestoes_v2.json`).
- Lê no site da Lielu as saídas com `italia-do-norte` no link, com dia marcado e preço (`site_lielu.py`, leitor do C-3PO).
  Hoje são 3 roteiros: Itália Clássica, Encantos da Itália e Itália do Norte: Montanhas, Lagos e Vinícolas (decisão de 10/12/2026).
- Iniciante, Intermediário e Experiente: Itália do Norte nos cartões 1 e 2 (regra no topo de `gerar_v4.py`). Cartões 3 a 6 = os da V2.
- Conferência antes de gravar: formato igual ao da página, Itália do Norte só com saídas do site de hoje, sem preço.
  Se falhar, o passo sai com erro, nada é gravado e a lista de ontem continua no ar.

Teste local: `python3 -I gerar_v4.py --saida /tmp/teste.json`
