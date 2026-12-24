# Cabine de Natal — Anna & Guto

Photobooth de Natal em uma página só (`index.html` + galeria `fotos.html`),
pensado pra rodar num aparelho fixo na festa (iPad).

**Convidado** escolhe entre os frames de Natal criados pela Anna (até 6)
ou a tirinha normal, escolhe preto & branco ou colorida, tira 4 fotos com
countdown — com ring light (moldura branca ao redor do vídeo), flash de
luz ao redor na captura, tic-tic no countdown e som de flash — e recebe por QR code ou
Compartilhar: a tirinha (com animação e som de impressão saindo da
máquina) ou as 4 fotos separadas (um link só, galeria com baixar uma por
uma ou todas num .zip). A opção de e-mail está escondida no código.

**Galeria de recuperação:** cada sessão (tirinha + 4 fotos + URLs dos QRs)
fica salva no aparelho (IndexedDB) por 7 dias, com botão "Galeria" na
cabine e no resultado. Abrir uma sessão mostra a mesma tela de resultado,
com o mesmo QR já gerado e o Compartilhar pra salvar/AirDrop de novo.
Dá pra apagar uma ou todas; sessões com mais de 7 dias somem sozinhas.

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
