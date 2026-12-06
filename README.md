# Atas vigentes: base de dados

Base de itens de atas de registro de preço vigentes, montada a partir de dados públicos do Portal Nacional de Contratações Públicas (PNCP) e do Compras.gov.br (dados abertos). Serve à busca **Atas Vigentes** (https://atas-vigentes.lovable.app).

O banco é um SQLite cortado em pedaços (`db.sqlite3.000`, `.001`...), lido pelo navegador aos pedaços com a biblioteca sql.js-httpvfs. `config.json` descreve os pedaços e `meta.json` traz a data de geração e os totais.

Os dados reproduzem o que os órgãos publicaram. Confira sempre a ata no link oficial antes de aderir.
