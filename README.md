# Cabine de Natal — Anna & Guto

Photobooth de Natal em uma página só (`index.html`), pensado pra rodar num
aparelho fixo na festa (laptop/iPad).

**Convidado** só vê um toggle — *Frame de Natal* ou *Tirinha normal* — tira
4 fotos com countdown e, no final, escaneia o QR code pra ver e baixar a
tirinha no próprio celular. Alternativas na tela final: botão
*Compartilhar* (folha do sistema — AirDrop no iPad, Mail com anexo etc.) e
envio por e-mail (abre o Mail do aparelho com o link temporário).

**Configuração (só a Anna):** abra com `?config=1` no final do link, ou
segure o título da cabine por 2 segundos. Dá pra definir título, textos,
tema do frame, ícones (luzinhas/estrelas/neve), filtro, frame próprio em
PNG transparente e o prazo de expiração do link do QR. Fica salvo no
aparelho (localStorage); o botão “copiar link com esta configuração” leva
os ajustes pra outro aparelho.

A tirinha do QR sobe pra um link temporário e sem listagem
(tmpfiles.org), acessível só por quem tem o QR, e é apagada sozinha no
prazo configurado (padrão 24h).

Publicado via GitHub Pages: https://annagabriela.github.io/natal-photobooth/
