# Cabine de Natal — Anna & Guto

Photobooth de Natal em uma página só (`index.html`), pensado pra rodar num
aparelho fixo na festa (iPad).

**Convidado** escolhe entre os frames de Natal pré-definidos pela Anna
(até 3) ou a tirinha normal, escolhe preto & branco ou colorida, tira
4 fotos com countdown e, no final, recebe por QR code, AirDrop
(compartilhar) ou e-mail — a tirinha ou as 4 fotos separadas. Nas fotos
separadas é um QR/link só: abre `fotos.html`, uma galeria com as 4 fotos
(baixar uma por uma ou todas juntas num .zip).

**Configuração (só a Anna):** abra com `?config=1` no final do link, ou
segure o título da cabine por 2 segundos. Cada um dos 3 frames tem nome,
tema, textos, ícones (luzinhas/estrelas/neve), PNG próprio opcional e
liga/desliga. Também define filtro inicial, frame inicial e prazo de
expiração dos links. Fica salvo no aparelho (localStorage); o botão
“copiar link com esta configuração” leva os ajustes pra outro aparelho.

As fotos do QR/e-mail sobem pra links temporários e sem listagem
(tmpfiles.org), acessíveis só por quem tem o QR ou o e-mail, e são
apagadas sozinhas no prazo configurado (padrão 24h). AirDrop e download
local não sobem nada.

Publicado via GitHub Pages: https://annagabriela.github.io/natal-photobooth/
