IMERSÃO BIOMEDICINA — UFPR
============================

Arquivos:
- index.html: bloco completo para uso em HTML personalizado do WordPress.
- dados-imersao.json: cópia externa da estrutura de dados para facilitar edição.
- Edital-I-Imersao-Biomedicina.pdf: edital da I edição.

COMO USAR NO WORDPRESS
1. Abra index.html.
2. Copie todo o conteúdo.
3. Cole em um bloco "HTML personalizado".
4. Publique/visualize.

IMPORTANTE SOBRE O EDITAL
O HTML usa, por padrão:
  "url":"Edital-I-Imersao-Biomedicina.pdf"

No WordPress, envie o PDF para a Biblioteca de Mídia e substitua esse valor pela URL pública do PDF.

COMO ADICIONAR FOTOS
No JSON dentro do HTML, localize "galeria" e troque:
  "src":""
por:
  "src":"https://.../foto.jpg"

COMO ADICIONAR UMA NOVA EDIÇÃO
Duplique um objeto dentro de "edicoes" e altere nome, ano, data, status,
vagas, modalidade, cidade, resumo, edital e galeria.

EXEMPLO DE STATUS
- "inscrições abertas"
- "inscrições encerradas"
- "resultado publicado"
- "realizada"

O arquivo dados-imersao.json contém a mesma base em formato externo.
