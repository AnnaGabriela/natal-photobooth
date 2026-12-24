# Cabine de Natal — Anna & Guto

Photobooth de Natal em uma página só (`index.html` + galeria `fotos.html`),
pensado pra rodar num aparelho fixo na festa (iPad).

**Convidado** escolhe entre os frames de Natal criados pela Anna (até 6)
ou a tirinha normal, escolhe preto & branco ou colorida, tira 4 fotos com
countdown — com ring light (tela branca ao redor do vídeo) e flash de tela
na hora da captura — e recebe por QR code, AirDrop (compartilhar) ou
e-mail: a tirinha ou as 4 fotos separadas (um link só, galeria com baixar
uma por uma ou todas num .zip).

**Configuração (só a Anna):** `?config=1` no final do link, ou segurar o
título da cabine por 2 segundos. Dá pra adicionar/remover/duplicar frames
e mudar tudo em cada um: nome, cores (fundo/texto/destaque/texto
leve/borda, com temas prontos), fonte, textos, ícones
(luzinhas/estrelas/corações/neve) e PNG próprio. Também: título,
subtítulo, ring light, flash, filtro e frame iniciais, prazo dos links.
Salvo no aparelho (localStorage); "copiar link com esta configuração"
leva os ajustes pra outro aparelho.

As fotos do QR/e-mail sobem pra links temporários e sem listagem
(tmpfiles.org), só acessíveis por quem tem o QR ou o e-mail, apagados
sozinhos no prazo configurado (padrão 24h). AirDrop e download local não
sobem nada.

Publicado via GitHub Pages: https://annagabriela.github.io/natal-photobooth/
