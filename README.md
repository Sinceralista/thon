# Thon

Assistente de voz para Windows: você chama pelo nome ("Olá, Thon"), ele responde em voz e age no
computador (programas, arquivos, navegador, agenda, lembretes, e-mail, WhatsApp e mais), sempre
com confirmação nas ações importantes.

Este repositório guarda só os **instaladores** e o arquivo de **atualização automática**
(`thon-update.json`). O Thon instalado consulta o Release mais recente uma vez por dia.

## Instalar

1. Baixe o `Thon-Setup-<versão>.exe` do [Release mais recente](../../releases/latest).
2. Dê dois cliques. Instala só para o seu usuário, sem pedir administrador.
3. Se o Windows avisar "editor desconhecido": **Mais informações** › **Executar assim mesmo**
   (o instalador ainda não tem assinatura digital).
4. Abra o Thon, clique na engrenagem e cole a chave do Gemini (grátis em aistudio.google.com/apikey).

## Atualizações

O Thon baixa a versão nova só se o arquivo bater com a impressão digital (SHA-256) publicada no
`thon-update.json`; se não bater, ele apaga o arquivo e não instala nada.
