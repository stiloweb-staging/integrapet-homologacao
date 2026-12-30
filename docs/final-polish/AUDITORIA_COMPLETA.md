# Auditoria completa: Fase A (diagnóstico)

**Data:** 30/12/2026 · **Base auditada:** commit `31c241d` (tag local `checkpoint-pre-final-polish`) · **Nada no site foi alterado nesta fase.**

## Resumo
- 23 páginas, 82 dobras, 161 capturas de tela (7 resoluções) e 164 capturas de dobras.
- 35 problemas: **7 P0**, **14 P1**, **10 P2**, **4 P3**.
- 14 posso corrigir sozinho (Fase B), 8 precisam da sua aprovação (Fase C) e 13 dependem do hospital.
- A base técnica está sólida: sem rolagem lateral, sem links internos quebrados, acessibilidade automática sem violações e Lighthouse mobile 98 na Home.
- O que reprova o site hoje é **conteúdo e fotografia**, não código.

## Limites desta auditoria
- O manual da marca e o arquivo "INFORMAÇÕES - INTEGRAPET.docx" não estão neste ambiente. Usei o PRD (PDF e versão refinada) e os tokens de cor e fonte já aplicados no site.
- Só o site compilado está disponível. O código-fonte (repositório `INTEGRAPET`) não está acessível.
- Impeccable e UI UX Pro Max não estão instalados. Usei Playwright, axe-core e Lighthouse.
- Não testados: Firefox e Safari (só Chromium instalado), leitor de tela, aparelhos reais, e os links externos (wa.me, Google Maps e site do BSPET), bloqueados nesta rede.
- A avaliação de fotos é visual. Não consigo afirmar se uma foto foi gerada por IA, só apontar sinais.

## Problemas por prioridade

### P0: Crítico

| ID | Categoria | Página | Problema | Evidência | Solução proposta | Quem resolve |
| --- | --- | --- | --- | --- | --- | --- |
| A01 | Funcional | Home | Abertura em vídeo cobre a Home por 10,4 s na primeira visita | Medido com Playwright sem movimento reduzido: 10.393 ms no desktop e 10.383 ms no celular até a Home aparecer. Durante esse tempo não há botão de Emergência nem WhatsApp, só "Pular abertura". Contraria RF-01, RF-03 e o item 2.3 do PRD (sem preloader bloqueante). | Manter a animação da logo, mas sem bloquear: cabeçalho e barra de emergência visíveis por cima, e encerramento automático em até 2,5 s. | Claude (Fase B) |
| A02 | Conteúdo | Todas | "24h" anunciado sem validação operacional | O termo aparece no título, no H1 da Home, no menu, nos botões e em /servicos/emergencia/. O PRD (D02) exige confirmação do hospital antes de publicar. | Cliente confirma por escrito o funcionamento 24h e o telefone que atende de madrugada. | Hospital |
| A03 | Conteúdo | Todas | Dois telefones convivendo sem regra clara | Emergência usa (62) 3626-6647. Os demais botões "Ligar", os blocos "Telefone e WhatsApp" e os dados estruturados usam (62) 99214-6359. Não há confirmação de que o 99214-6359 atende ligação. | Cliente define qual número recebe ligação. Depois, unificar rótulos (Telefone / WhatsApp / Emergência) em todas as páginas e no JSON-LD. | Hospital |
| A04 | Conteúdo | 8 páginas de serviço | Páginas novas sem conteúdo clínico | Clínica geral, hematologia, oncologia, emergência, cirurgias, internação, exames laboratoriais e exames de imagem mostram o aviso "Conteúdo clínico a redigir e revisar por médico-veterinário" no lugar de "Para quem é". Passos de "Como funciona" são genéricos e iguais nas 8. | Cliente envia ou aprova o texto de cada serviço. Não publicar em produção antes disso. | Hospital |
| A05 | Conteúdo | Home | Banner com campanhas fictícias | As três campanhas (vacinação, doador de sangue, check-up do idoso) são exemplos criados para demonstrar o componente. O PRD proíbe publicidade fictícia. | Receber campanhas reais (título, texto, imagem, período) ou publicar com o banner oculto até existir a primeira. | Hospital |
| A06 | Imagem | Home, Corpo Clínico | Fotos das doutoras precisam de original e autorização | equipe-1 e equipe-2 têm textura de pelo e de pele muito suavizada, com aparência de imagem tratada ou gerada por IA. Em equipe-1 os dois cães aparecem com acesso venoso e bandagem. Em equipe-2 o corpo do cão é uma massa de pelo sem membros anteriores definidos e a foto é uma selfie. Os dois cenários não conversam entre si. | Solicitar as fotos originais sem tratamento e a autorização de uso de imagem com nome. Idealmente, refazer os quatro retratos na mesma sessão. | Hospital |
| A07 | Conteúdo | Home, Hospital | "Banco de sangue próprio" x BSPET como empresa separada | A Home e o Hospital afirmam banco de sangue próprio. A seção BSPET diz que é empresa do mesmo grupo, com atendimento e contatos próprios. | Cliente define a redação correta. Ajustar os dois trechos para não se contradizerem. | Hospital |

### P1: Alta prioridade

| ID | Categoria | Página | Problema | Evidência | Solução proposta | Quem resolve |
| --- | --- | --- | --- | --- | --- | --- |
| A08 | Responsivo | Home | Legenda da foto da Dra. Luana cortada no celular | Em 360, 390 e 430 px a legenda "Dra. Luana Pureza · Hematologia e Oncologia" passa da largura da foto, perde o início ("a. Luana") e invade a foto ao lado. | Quebrar a legenda em duas linhas ou reduzir para o nome, com a especialidade abaixo. | Claude (Fase B) |
| A09 | Imagem | Corpo Clínico | Recorte da foto da Dra. Luana corta um dos cães no celular | Em 390 px o cão da esquerda aparece pela metade na máscara arredondada. | Ajustar object-position e proporção da máscara no celular. | Claude (Fase B) |
| A10 | Imagem | Home, Hospital, serviços | Nenhuma foto real do hospital | Estrutura, laboratório, banco de sangue, internação, centro cirúrgico, imagem, fachada e recepção não têm foto. As 12 páginas de serviço não têm nenhuma imagem. | Sessão de fotos no hospital (ver briefing em PROMPTS_NOVOS_ASSETS.md). Não usar imagem gerada como prova de estrutura. | Hospital |
| A11 | Imagem | Home | olhar-gato: imagem inadequada | Macro de olho azulado e opaco, escuro, com 665 px (ampliado 1,5x). Em contexto veterinário pode sugerir doença ocular e destoa da paleta clara. | Substituir por foto de gato saudável, clara, na paleta da marca. | Você aprova (Fase C) |
| A12 | Imagem | Home | Dois pares diferentes de cão e gato | O vídeo do topo mostra golden com filhote cinza e branco. A seção "Cuidado que acolhe" mostra golden com gato rajado em ilustração de estética artificial. O visitante vê dois mascotes. | Escolher um par e usar em todo o site. | Você aprova (Fase C) |
| A13 | Imagem | Home | Vídeo do topo em baixa resolução | hero-cao-gato tem 560x560 px e é exibido em até 640 px, sem versão para telas de alta densidade. O pôster tem 640 px. | Obter o vídeo original em 1080 px ou mais e reexportar. | Hospital |
| A14 | Conteúdo | Contato, Atendimento | Sem mapa e sem horários | RF-08 pede mapa e horários. Contato tem só o link "Como chegar". A página Atendimento tem "horários" no título e não mostra nenhum. | Cliente confirma os horários. Incluir mapa carregado sob demanda e bloco de horários. | Hospital |
| A15 | Conteúdo | Notícias | Notícias incompletas | Só 2 artigos, ambos marcados como rascunho, sem autor, revisor e data. Não há busca nem categorias (RF-07) nem ferramenta de publicação sem código (RF-10). | Definir quem publica e por qual ferramenta. Revisão veterinária dos 2 artigos. | Hospital |
| A16 | Conteúdo | Home, Corpo Clínico | Corpo clínico duplicado e incompleto | Dra. Luana e Dra. Ana Cristina aparecem duas vezes na mesma página (foto e cartão). Dra. Daiane e Dra. Amanda não têm foto. Nenhuma tem CRMV. | Unificar em um cartão por médica (foto, nome, especialidade, formação). Solicitar fotos e CRMV. | Claude (Fase B) |
| A17 | SEO | Todas | SEO técnico desatualizado | Sem canonical e sem og:image em 23 páginas. JSON-LD lista só 4 serviços, sem horário e com um telefone. Títulos "Equipe" e "Conhecimento" e trilhas de navegação não acompanham os novos nomes. Descrição da Home cita só 4 especialidades. Sem sitemap.xml. | Atualizar títulos, descrições, trilhas e JSON-LD. Canonical e sitemap dependem do domínio final. | Claude (Fase B) |
| A18 | Medição | Todas | Eventos de clique não são medidos | Os links têm data-event (appointment_click, emergency_click etc.), mas não há nenhum script de analytics no site. O PRD pede medição como critério de aceite. | Cliente escolhe a ferramenta e o tratamento de consentimento (LGPD). | Hospital |
| A19 | Conteúdo | Serviços, Home | Listas de especialidades desatualizadas | "Outras especialidades" nas páginas de serviço lista só otologia, alergologia e diagnóstico. O passo 2 do agendamento na Home cita só 4 especialidades. | Atualizar as listas para os 12 serviços. | Claude (Fase B) |
| A20 | UI | Especialidades | Dois estilos de cartão na mesma página | Os 4 serviços originais usam cartão creme com "Como funciona". Os 8 novos usam cartão branco com "Ver detalhes", em 5 colunas, com a última linha incompleta. | Usar um único modelo de cartão e uma grade de 3 ou 4 colunas. | Claude (Fase B) |
| A21 | UI | Todas | Faixa de aviso alta e com texto interno | No celular a faixa ocupa 107 px (5 linhas). O texto fala em "12 dados obrigatórios pendentes", que é recado interno. | Encurtar para uma linha: "Prévia de homologação. Ainda não é o site oficial." | Claude (Fase B) |

### P2: Refinamento

| ID | Categoria | Página | Problema | Evidência | Solução proposta | Quem resolve |
| --- | --- | --- | --- | --- | --- | --- |
| A22 | UI | Home | Home muito longa e repetitiva | 15.424 px de altura no celular (cerca de 18 telas) e 15 seções. Três grades de cartões seguidas (Mais serviços, Estrutura, Diferenciais) com cara de modelo pronto. | Compactar sem remover conteúdo: estrutura e diferenciais em faixa única, serviços em 2 colunas no celular. | Claude (Fase B) |
| A23 | UI | 12 páginas de serviço | Áreas vazias e FAQ com uma pergunta | Grande espaço em branco entre "Como funciona" e o contato. As 4 páginas originais têm só 1 pergunta frequente. As 8 novas não têm nenhuma. | Cliente aprova mais perguntas. Incluir foto e reduzir o respiro vertical. | Você aprova (Fase C) |
| A24 | Imagem | Home, Hospital, Corpo Clínico | Fotos ampliadas além da resolução | vinculo-tutora-cao chega a 1,96x, equipe-1 e equipe-2 a 1,62x, olhar-gato a 1,5x do tamanho original. | Obter originais maiores (mínimo 1600 px no lado menor). | Hospital |
| A25 | UI | Home | Forma laranja deformada | Na seção "Cuidado que acolhe" a forma laranja é esticada 1,4x (object-fit: fill). | Corrigir a proporção no CSS. | Claude (Fase B) |
| A26 | Imagem | Todas | Tratamento de cor desigual entre fotos | equipe-2 é muito alaranjada, equipe-1 é clínica e neutra, as fotos de tutores têm três tratamentos diferentes. | Padronizar temperatura e contraste depois de receber os originais. | Você aprova (Fase C) |
| A27 | Conteúdo | Home | Texto do topo longo no celular | 7 linhas antes do botão. A frase sobre a DermoPet repete o que está na página Hospital. | Encurtar para 2 frases no celular. Mantém o texto aprovado no desktop. | Você aprova (Fase C) |
| A28 | Navegação | Atendimento | Página fora das seis abas | /atendimento/ só é acessada pelo rodapé e por um botão do Contato, e repete o Contato. | Decidir: fundir com Contato ou manter como apoio. | Você aprova (Fase C) |
| A29 | Conteúdo | Privacidade | Política em minuta | Aviso "Minuta", razão social e CNPJ pendentes, e-mail de contato "será informado". | Cliente envia os dados e o jurídico revisa. | Hospital |
| A30 | Acessibilidade | Todas | Nome do botão de emergência repetido | O leitor de tela lê "Emergência Emergência 24h" no botão do topo. | Corrigir o rótulo. | Claude (Fase B) |
| A31 | Acessibilidade | Atendimento | Link "Ver no Google Maps" com 25 px de altura | Abaixo do mínimo confortável de toque (44 px). | Aumentar a área de toque. | Claude (Fase B) |

### P3: Evolução futura

| ID | Categoria | Página | Problema | Evidência | Solução proposta | Quem resolve |
| --- | --- | --- | --- | --- | --- | --- |
| A32 | Imagem | Arquivos | tutora-gato.jpg não é usada | Arquivo publicado sem uso, com resto de letreiro laranja no canto inferior esquerdo. | Remover do pacote ou limpar o letreiro antes de usar. | Claude (Fase B) |
| A33 | Imagem | Notícias | Cão com dentes à mostra | Em tutora-cao-casa o cão olha para a tutora com os dentes aparentes. É uma foto natural, mas pode ser lida como rosnado. | Avaliar troca quando houver fotos novas. | Você aprova (Fase C) |
| A34 | Performance | Home | 44 KB de JavaScript sem uso | Apontado pelo Lighthouse. Não afeta a nota (98). | Otimizar só no código-fonte. | Claude (Fase B) |
| A35 | UI | Especialidades | Mesmo ícone para vários serviços | O estetoscópio se repete em dermatologia, otologia, clínica geral e oncologia. | Desenhar ícones próprios, seguindo o manual. | Você aprova (Fase C) |

## Motion
| Item | Resultado |
|---|---|
| Abertura com a logo | 10,4 s cobrindo a Home (problema A01) |
| Vídeo do topo | 7 s, sem som, sem repetição, com botão de pausa. Adequado |
| Deslocamento de layout (CLS) ao rolar | 0,000 a 0,023 nas 4 páginas medidas. Dentro da meta |
| Elementos invisíveis depois da rolagem | Nenhum |
| Tarefas longas | 0 ms no desktop, 51 ms no celular (Home) |
| Movimento reduzido | Respeitado: abertura não toca e o conteúdo aparece completo |
| Banner de campanhas | Troca a cada 6 s, pausa no foco e no mouse, botões de anterior, próximo e pausar. Inicia pausado com movimento reduzido |

## O que passou
- Rolagem lateral: nenhuma em 161 capturas (1920, 1440, 1366, 768, 430, 390 e 360 px).
- Links internos e arquivos: nenhum quebrado em 23 páginas.
- Console: sem erros.
- Emergência ou WhatsApp visíveis sem rolar em todas as páginas e resoluções.
- Um H1 por página, títulos e descrições únicos.
- Todas as páginas seguem com `noindex`.
