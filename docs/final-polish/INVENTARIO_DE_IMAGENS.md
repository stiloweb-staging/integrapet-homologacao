# Inventário de imagens

Todas as imagens do site foram abertas e avaliadas em tamanho ampliado. Cópias para conferência estão em `screenshots/imagens/`.

**Resultado da checagem anatômica:** não encontrei patas duplicadas, olhos desalinhados ou animais fundidos a objetos. Os pontos de atenção são textura artificial, resolução baixa e composição.

## Imagens existentes
| Imagem | Onde aparece | Arquivo | Classificação | Avaliação | Solução e formato | Prioridade |
| --- | --- | --- | --- | --- | --- | --- |
| hero-cao-gato (vídeo e pôster) | Home, topo | video/hero-cao-gato.mp4 | TRATAR | Anatomia natural, filmagem real. Resolução baixa (560 px). Cauda do gato cortada na borda direita. | Obter original em 1080 px ou mais. 1:1, MP4 e WebM. | P1 |
| intro-logo (vídeo) | Home, abertura | video/intro-logo.mp4 | APROVADA | Animação da logo correta. O problema é o tempo de exibição (A01), não o arquivo. | Manter. | — |
| pet | Home, "Cuidado que acolhe" | _astro/pet.*.png | SUBSTITUIR | Sem deformação anatômica (patas e olhos corretos). Estética artificial, pelo muito liso, língua do cão sobre a cabeça do gato, base reta. 739 px. Par de animais diferente do vídeo. | Novo recorte do mesmo par do vídeo, PNG com transparência, 1600x1200. | P1 |
| equipe-1 (Dra. Luana Pureza) | Home e Corpo Clínico | _astro/equipe-1.*.jpg | SOLICITAR AO CLIENTE | Pelo e pele muito suavizados. Os dois cães com acesso venoso e bandagem. Cão da esquerda com a pata junto ao focinho. Cortada no celular. | Foto original sem tratamento ou novo retrato. Vertical 4:5, mínimo 1600x2000. | P0 |
| equipe-2 (Dra. Ana Cristina) | Home e Corpo Clínico | _astro/equipe-2.*.jpg | SOLICITAR AO CLIENTE | Selfie com o braço em primeiro plano. Corpo do cão sem membros anteriores definidos. Cor muito alaranjada. Cenário diferente da outra foto. | Novo retrato no mesmo padrão da equipe. Vertical 4:5, mínimo 1600x2000. | P0 |
| vinculo-tutora-cao | Home (dupla) e Hospital | _astro/vinculo-tutora-cao.*.jpg | TRATAR | Mãos e focinho corretos. Estética levemente artificial. 753 px, ampliada até 1,96x. Rosto da tutora cortado nos olhos em alguns recortes. | Versão maior (1600 px) e ajuste de recorte. | P2 |
| olhar-gato | Home (dupla) | _astro/olhar-gato.*.jpg | SUBSTITUIR | Olho azulado e opaco, imagem escura, 665 px. | Gato saudável, claro, na paleta. Vertical 3:4, 1200x1600. | P1 |
| cao-cuidado | Notícias e artigo | _astro/cao-cuidado.*.jpg | APROVADA | Foto natural, anatomia correta. Dedo da pessoa cortado na borda, aceitável. | Manter. | — |
| tutora-cao-casa | Notícias | _astro/tutora-cao-casa.*.jpg | APROVADA | Foto natural. Ressalva: cão com dentes à mostra (A33). | Manter por enquanto. | P3 |
| tutora-gato | Não usada | _astro/tutora-gato.*.jpg | CORRIGIR | Resto de letreiro laranja no canto inferior esquerdo. Mãos e patas corretas. | Limpar o letreiro se for usar. Caso contrário, remover. | P3 |
| laranja, verde | Home, "Cuidado que acolhe" | _astro/laranja.*.png, verde.*.png | CORRIGIR | Grafismos corretos. A forma laranja é exibida esticada 1,4x. | Ajuste de CSS (A25). | P2 |
| raios, coracao | Home, "Cuidado que acolhe" | _astro/raios.*.png, coracao.*.png | APROVADA | Grafismos da marca. | Manter. | — |
| Ícones (8) | Serviços, rodapé, botões | icons/*.png | APROVADA | Nítidos. Estetoscópio repetido em 4 serviços (A35). | Manter. | P3 |
| Logo e favicon | Todas | SVG embutido, favicon.svg | APROVADA | Vetorial, cores do manual. | Manter. | — |

## Imagens que faltam
| Imagem | Onde entra | Classificação | Proporção e tamanho | Prioridade |
| --- | --- | --- | --- | --- |
| Fachada do hospital | Contato, Hospital, og:image | SOLICITAR AO CLIENTE | Horizontal 3:2, 2400x1600 | P1 |
| Recepção | Hospital | SOLICITAR AO CLIENTE | Horizontal 3:2, 2400x1600 | P1 |
| Laboratório | Home, Hospital, Exames laboratoriais | SOLICITAR AO CLIENTE | Horizontal 3:2, 2400x1600 | P1 |
| Banco de sangue | Home, Hospital, Hematologia | SOLICITAR AO CLIENTE | Horizontal 3:2, 2400x1600 | P1 |
| Internação | Home, Hospital, Internação | SOLICITAR AO CLIENTE | Horizontal 3:2, 2400x1600 | P1 |
| Centro cirúrgico | Home, Hospital, Cirurgias | SOLICITAR AO CLIENTE | Horizontal 3:2, 2400x1600 | P1 |
| Diagnóstico por imagem | Home, Hospital, Exames de imagem | SOLICITAR AO CLIENTE | Horizontal 3:2, 2400x1600 | P1 |
| Retrato Dra. Daiane Galiano | Corpo Clínico | SOLICITAR AO CLIENTE | Vertical 4:5, 1600x2000 | P1 |
| Retrato Dra. Amanda de Sá Mendonça | Corpo Clínico | SOLICITAR AO CLIENTE | Vertical 4:5, 1600x2000 | P1 |
| Consulta em andamento (dermatologia, clínica geral) | Páginas de serviço | SOLICITAR AO CLIENTE | Horizontal 3:2, 2400x1600 | P2 |
| Imagem de compartilhamento (og:image) | Todas | CRIAR | 1200x630, JPG | P1 |
| Imagens das campanhas | Home, banner | SOLICITAR AO CLIENTE | 1600x600, JPG ou WebP | P0 |
| Gato saudável (substitui olhar-gato) | Home | CRIAR | Vertical 3:4, 1200x1600 | P1 |
| Par cão e gato único | Home | CRIAR | PNG transparente, 1600x1200 | P1 |
| Capas de artigos | Notícias | CRIAR | Horizontal 3:2, 1600x1067 | P2 |

## Medidas automáticas
- Ampliação máxima encontrada: vinculo-tutora-cao 1,96x, equipe-1 e equipe-2 1,62x, olhar-gato 1,5x.
- Imagens quebradas: nenhuma. Imagens fora da primeira dobra usam carregamento preguiçoso.
- Formatos servidos: AVIF, WebP e JPG, com vários tamanhos.
