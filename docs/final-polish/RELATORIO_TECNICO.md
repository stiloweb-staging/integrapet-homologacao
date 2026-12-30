# Relatório técnico

## Ambiente
- Site estático (Astro compilado), 23 páginas, servido localmente em `/integrapet-homologacao/`.
- Ferramentas: Playwright (Chromium), axe-core, Lighthouse, ffmpeg, Pillow.
- Checkpoint: tag local `checkpoint-pre-final-polish` no commit `31c241d`.

## Lighthouse (mediana de 3 execuções, celular simulado, servidor local)
| Página | Performance | Acessibilidade | Boas práticas | SEO | LCP (ms) | CLS | TBT (ms) | Peso (KB) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| contato | 100 | 100 | 100 | 63 | 1201 | 0.03 | 0 | 186 |
| dermatologia | 100 | 100 | 100 | 63 | 1201 | 0.0 | 0 | 195 |
| equipe | 99 | 100 | 100 | 66 | 2026 | 0.0 | 0 | 282 |
| home | 98 | 100 | 100 | 66 | 1954 | 0.001 | 52 | 911 |
| homedesk | 100 | 100 | 100 | 66 | 441 | 0.0 | 0 | 911 |
| hospital | 99 | 100 | 100 | 66 | 1952 | 0.03 | 0 | 228 |
| oncologia | 100 | 100 | 100 | 63 | 1201 | 0.0 | 0 | 195 |

- `homedesk` é a Home em perfil desktop, 1 execução.
- SEO baixo só pela regra "página bloqueada para indexação", que é intencional na homologação.
- Servidor local não tem latência de rede real. Em produção o LCP tende a ser um pouco maior.
- Variação da Home em Performance: [94, 98, 98].

## Responsivo
| Largura | Páginas | Rolagem lateral | Altura da Home (px) | Faixa de aviso (px) |
| --- | --- | --- | --- | --- |
| 1920 | 23 | 0 | 11618 | 52 |
| 1440 | 23 | 0 | 11260 | 52 |
| 1366 | 23 | 0 | 10944 | 52 |
| 768 | 23 | 0 | 12456 | 52 |
| 430 | 23 | 0 | 15098 | 89 |
| 390 | 23 | 0 | 15424 | 107 |
| 360 | 23 | 0 | 15662 | 107 |

## SEO técnico
- `robots.txt`: `Disallow: /` e `noindex, nofollow` em todas as páginas (correto para homologação).
- Canonical: ausente em 23 páginas. og:image: ausente em 23.
- JSON-LD `VeterinaryCare`: telefone +55 62 99214-6359, 4 serviços, sem `openingHours`.
- sitemap.xml: não existe.
- Títulos e descrições: todos únicos.

## Funcional
- Links internos: 0 quebrados. Arquivos referenciados: 0 ausentes.
- Destinos externos: wa.me/5562992146359, Google Maps e bancodesanguepet.com.br (não testados).
- Telefones em links: +55 62 3626-6647 e +55 62 99214-6359.
- Eventos marcados: appointment_click, article_view, contact_click, directions_click, emergency_click, service_view. Nenhum script de medição instalado.
- Formulários: não há (formulário de contato desativado por decisão anterior).

## Vídeos
- `hero-cao-gato`: 560x560, 7 s, 337 KB (MP4) e 332 KB (WebM).
- `intro-logo`: 640x640, 9,6 s, 73 KB (MP4) e 59 KB (WebM).

## Publicação
- As alterações anteriores estão na `main`, mas a publicação do GitHub Pages estava parada na fila por um incidente do GitHub Actions na última conferência.
- Os ajustes do PRD foram feitos no site compilado. Um novo build pelo código-fonte sobrescreve tudo.
