# Prompts e briefings de novos assets

Nenhuma imagem foi gerada. Geração por serviço pago só com a sua autorização.

## Revisão crítica antes dos prompts

**Red team (o que pode dar errado):**
1. Imagem gerada de laboratório ou centro cirúrgico vira propaganda enganosa: o tutor vê uma estrutura que não existe.
2. Retrato gerado de médica real altera rosto e identidade, e pode gerar problema jurídico.
3. Prompt vago gera animal com pata extra, olho torto ou pelo de plástico, que é o defeito que esta auditoria quer eliminar.
4. Cada imagem com uma luz diferente repete a colcha de retalhos atual.
5. Fundo colorido gerado não bate com os tons exatos da marca.

**Blue team (como os prompts abaixo respondem):**
1. Estrutura e pessoas reais: **só fotografia real**, com briefing para fotógrafo (seção A). Sem prompt de geração.
2. Geração só para imagens ilustrativas de animais (seção B), sempre com rótulo interno "ilustrativa".
3. Cada prompt traz bloco de anatomia e lista do que evitar.
4. Todos usam o mesmo bloco de luz e cor.
5. Fundo sempre neutro ou transparente. A cor da marca entra no CSS.

## A. Briefing para fotógrafo (fotos reais)

**Padrão para todas:** luz natural ou flash rebatido suave, 5000 a 5600 K, sem filtro de cor, fundo organizado, sem marcas de terceiros aparentes, arquivo original em alta (mínimo 2400 px no lado maior), autorização de imagem assinada por todas as pessoas.

| # | Foto | Enquadramento | Observações |
|---|---|---|---|
| A1 | Retrato de cada uma das 4 médicas | Vertical 4:5, plano médio (cintura para cima), olhar para a câmera, 25% de respiro acima da cabeça | Mesmo local, mesma luz e mesmo uniforme para as 4. Sem selfie. Pode segurar um animal saudável, sem acesso venoso ou bandagem |
| A2 | Fachada | Horizontal 3:2, de dia, com a identificação visível | Sem placas de carros |
| A3 | Recepção | Horizontal 3:2, altura dos olhos | Com ou sem pessoas, autorizadas |
| A4 | Laboratório | Horizontal 3:2, com equipamento em uso | Sem dados de pacientes em telas ou etiquetas |
| A5 | Banco de sangue | Horizontal 3:2 | Mostrar o equipamento real. Sem bolsas com identificação legível |
| A6 | Internação | Horizontal 3:2 | Animal calmo, com autorização do tutor |
| A7 | Centro cirúrgico | Horizontal 3:2, sala preparada | Sem procedimento em andamento |
| A8 | Diagnóstico por imagem | Horizontal 3:2 | Equipamento e profissional |
| A9 | Consulta | Horizontal 3:2, médica examinando um cão ou gato | Uma para dermatologia, uma para clínica geral |

## B. Prompts de geração (imagens ilustrativas)

**Bloco comum (colar no fim de todos):**
> Fotografia realista, lente 85 mm, f/2.8, luz natural difusa de janela, 5200 K, cores naturais sem filtro alaranjado, pelo com fios individuais visíveis e textura real, sem aparência de pintura ou plástico. Anatomia correta: quatro patas quando visíveis, cinco dedos nas patas dianteiras e quatro almofadas visíveis, olhos alinhados e do mesmo tamanho, orelhas simétricas, focinho proporcional, sem membros extras, sem fusão entre animais ou com objetos. Sem texto, sem logotipo, sem marca-d'água, sem coleira com escrita.

### B1. Par cão e gato (substitui `pet`)
- **Persona:** fotógrafo publicitário de animais.
- **Contexto:** imagem do mascote do site, usada sobre formas orgânicas laranja e verde.
- **Tarefa:** golden retriever adulto deitado, com um filhote de gato cinza e branco encostado no peito do cão, os dois olhando para a câmera, expressão calma, bocas fechadas ou levemente abertas, sem língua sobre o outro animal.
- **Regras:** corpo inteiro dos dois dentro do quadro, com 10% de margem em todos os lados. Fundo cinza neutro uniforme para recorte. Sombra de contato suave no chão.
- **Saída:** horizontal 4:3, 1600x1200, PNG.
- **Evitar:** cauda ou orelha cortada, pelo liso demais, olhos brilhando demais.

### B2. Gato saudável (substitui `olhar-gato`)
- **Persona:** fotógrafo de retratos de animais.
- **Contexto:** imagem do par "Ciência / Afeto" na Home, ao lado de uma foto quente de tutora com cão.
- **Tarefa:** retrato de gato adulto de pelo curto, olhos âmbar ou verdes límpidos e brilhantes, cabeça e peito visíveis, olhando levemente para o lado.
- **Regras:** fundo claro creme desfocado, 20% de respiro acima das orelhas, rosto no terço superior para caber em máscara arredondada.
- **Saída:** vertical 3:4, 1200x1600, JPG.
- **Evitar:** macro de olho, fundo escuro, olho azulado ou opaco.

### B3. Capas de artigos
- **Persona:** fotógrafo de estilo de vida.
- **Contexto:** capas da seção Notícias.
- **Tarefa:** uma cena por artigo. "Fases da vida": filhote e cão idoso lado a lado em um tapete. "Preparar para a consulta": gato dentro de caixa de transporte aberta, tranquilo.
- **Regras:** assunto centralizado, 15% de margem para recorte, ambiente doméstico claro.
- **Saída:** horizontal 3:2, 1600x1067, JPG.

### B4. Imagem de compartilhamento (og:image)
Não precisa de geração: montar com a logo, o fundo creme `#FFE3C5` e a frase "Hospital veterinário em Goiânia". 1200x630, JPG.
