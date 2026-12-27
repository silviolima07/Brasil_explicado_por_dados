# Banco de pautas

Registro inicial: 26/12/2026. São ideias e perguntas de pesquisa, não resultados nem afirmações já verificadas. As fontes listadas são candidatas; conferir a cobertura, definição, licença, ano e qualidade de cada base antes de produzir.

## Trilhas editoriais

| Trilha | Perguntas e episódios possíveis | Fontes públicas candidatas |
| --- | --- | --- |
| Demografia e envelhecimento | Onde a população idosa cresceu mais? Como se distribui por bairros? Quais cidades crescem ou perdem habitantes? | IBGE (Censos 2010 e 2022, SIDRA, estimativas e projeções), SEADE para SP |
| Meio ambiente e urbanização | Por que há bairros mais quentes? Como mudou a vegetação? Como se expandiram as áreas urbanas? | MapBiomas, INPE, Landsat, IBGE, INMET; estudos locais |
| Educação | Como as escolas se distribuem pelo território? Onde a oferta e o acesso são diferentes? O que mudou na educação básica? | INEP (Censo Escolar, IDEB), IBGE, dados municipais |
| Transporte e mobilidade | Como variam o acesso ao transporte, o tempo de deslocamento e a proximidade de serviços? | IBGE, dados municipais, GTFS quando disponível, OpenStreetMap (base colaborativa) |
| Saúde e equipamentos públicos | Onde estão os serviços e como se relacionam com população e acesso? | DATASUS/CNES, IBGE, dados municipais |
| Saneamento | Como o acesso a água e esgoto varia entre municípios e bairros? | IBGE, SINISA |
| Riscos ambientais | Onde população e áreas suscetíveis a eventos naturais se sobrepõem? | IBGE, CEMADEN, Serviço Geológico do Brasil, defesas civis |
| Economia e trabalho | Como mudou o emprego formal e a estrutura econômica dos municípios? | Novo Caged, RAIS, IBGE |
| Agricultura e alimentação | De onde vêm os alimentos produzidos no Brasil? Como a produção se distribui? | IBGE (PAM e PPM) |
| Território e turismo | O que os mapas e dados revelam sobre a história e a transformação de cidades? | IBGE, MapBiomas, fontes municipais e acervos licenciados |

## Prioridade inicial sugerida

Não é ranking de demanda comprovada. A seleção considera potencial narrativo, visualização, relevância social e facilidade de iniciar com conhecimento e materiais já disponíveis.

1. **Demografia:** O Brasil está envelhecendo. Nossas cidades estão preparadas?
2. **Meio ambiente urbano:** Por que alguns bairros são mais quentes?
3. **Cidade e transformação:** Como as cidades brasileiras cresceram e mudaram sua cobertura vegetal?
4. **Educação:** Como a localização das escolas influencia o acesso à educação?
5. **Mobilidade:** Como a localização de equipamentos públicos e a oferta de transporte afetam o acesso aos serviços?

Educação e transporte são trilhas promissoras, mas requerem atenção à comparabilidade: escola próxima não significa vaga disponível; distância em linha reta não equivale a tempo de viagem; a cobertura de dados GTFS varia por município. Não publicar rankings de acesso sem metodologia equivalente.

## Pauta piloto: envelhecimento e planejamento urbano

Título provisório: **O Brasil está envelhecendo. Nossas cidades estão preparadas?**

- Começar com o contexto nacional usando Censos 2010 e 2022.
- Mostrar a evolução do número e da proporção de pessoas com 60 anos ou mais (indicadores diferentes); separar crescimento absoluto de crescimento relativo.
- Selecionar cidades para comparação com critérios transparentes.
- Aproximar a análise para São José dos Campos, aproveitando o projeto existente de geoprocessamento e mapas do Censo 2022.
- Explorar a distribuição da população idosa e a localização das Casas do Idoso; buffers indicam proximidade geométrica, não garantem acessibilidade nem capacidade de atendimento.
- Investigar como a vegetação e as temperaturas superficiais se distribuem; cruzamento com população idosa pode ser um episódio complementar, desde que existam dados adequados. Temperatura de superfície não equivale diretamente à temperatura do ar nem demonstra efeitos individuais de saúde.
- Se usar setores censitários de 2010 e 2022, harmonizar seus limites ou evitar comparações diretas incompatíveis. Não inferir projeções por setor sem fonte apropriada.
- Concluir com os achados efetivamente demonstrados e as limitações, sem generalizar um único caso para todo o país.

### Storyboard inicial

1. Abertura com pergunta e imagens de contexto.
2. Mapa nacional e gráfico demográfico.
3. Comparação municipal com unidades e período.
4. Aproximação de São José dos Campos: mapa, imagens de apoio e infográficos.
5. Interpretação dos resultados e reflexão sobre planejamento urbano.
6. Créditos, fontes e link para metodologia.

## Pauta: Onde se vive melhor — na capital ou no interior?

**Título provisório:** Capital ou interior: onde se vive melhor no Brasil?

**Pergunta:** Como variam as condições de vida entre capitais e cidades do interior, e quais são as vantagens e limitações de cada perfil de município? Não pressupor uma resposta.

**Relevância:** interessa a quem cogita mudar de cidade, trabalha remotamente, busca oportunidades de emprego, tem filhos ou está se aposentando; tema nacional que permite identificação e debate baseado em evidências.

### Dimensões de análise

| Dimensão | Indicadores candidatos | Fontes candidatas |
| --- | --- | --- |
| Trabalho e renda | Renda domiciliar por pessoa e indicadores de emprego formal, com atenção à informalidade | IBGE, RAIS e Novo Caged |
| Habitação e custo de vida | Peso do aluguel na renda quando houver dados comparáveis; preços anunciados não equivalem a aluguéis efetivamente pagos | IBGE, levantamentos imobiliários complementares com cobertura verificada |
| Mobilidade | Tempo de deslocamento, condições de acesso aos serviços, quando comparáveis | IBGE, dados municipais |
| Saúde | Oferta de instalações e serviços por habitantes; acesso efetivo quando mensurável | DATASUS/CNES, IBGE |
| Educação | Escolarização, indicadores da educação básica e oferta de ensino | INEP, IBGE |
| Segurança | Taxas de ocorrências comparáveis por habitantes, com limites de registros e subnotificação | SINESP, secretarias estaduais |
| Ambiente urbano | Arborização, cobertura vegetal, calor superficial e saneamento | IBGE, MapBiomas, Landsat, SINISA |

### Como comparar

- Distinguir capitais, municípios não capitais integrantes de regiões metropolitanas e cidades do interior, evitando tratar todo município não capital como pequeno ou rural.
- Considerar porte populacional, região e características econômicas; estratificar a análise para não confundir efeitos de porte e localização.
- Comparar indicadores de períodos e definições equivalentes; mostrar recortes amostrais e denominadores.
- Exemplo de estudo de caso: São Paulo e São José dos Campos, com outras capitais e cidades do interior de diferentes regiões quando os dados permitirem. A dupla paulista ilustra a questão, mas não representa o país.
- Mostrar cada dimensão separadamente, com gráficos, mapas, imagens aéreas e infográficos. Evitar declarar um vencedor universal; se houver índice composto, explicitar pesos e testar sensibilidade.
- Examinar como condições objetivas se relacionam com diferentes fases e necessidades da vida (estudo, trabalho, família e aposentadoria), sem presumir preferências individuais.
- A conclusão deverá decorrer dos resultados; não inventar números, não garantir que uma categoria é superior e informar limitações de dados sobre custo de vida e bem-estar subjetivo.

### Desdobramento: série de episódios

A mesma pergunta pode originar uma série: custo de vida, trabalho, segurança, saúde, educação, mobilidade, ambiente urbano e síntese comparativa. Todos os episódios devem analisar indicadores verificáveis, com contexto nacional e estudos de caso.

### Qualidade de vida ao longo da vida

A escolha de onde morar depende das prioridades, necessidades, recursos e preferências de cada pessoa e família, que podem mudar ao longo do tempo. Investigar hipóteses, não afirmar que uma cidade menor é necessariamente mais barata, segura ou tranquila, nem que uma capital é necessariamente mais vantajosa.

| Perfil ilustrativo | Dimensões a investigar |
| --- | --- |
| Jovens estudando ou iniciando a carreira | Ensino superior e técnico, oportunidades de emprego, mobilidade, moradia |
| Casal com filhos pequenos | Creches, escolas, pediatria, segurança, tempo disponível para convivência, moradia |
| Família com filhos em idade escolar ou universitária | Continuidade educacional, oferta de cursos, serviços especializados, deslocamento |
| Pessoas em fase de consolidação profissional ou trabalho remoto | Renda e custo de vida, internet, conectividade e oportunidades compatíveis |
| Aposentadoria e envelhecimento | Custo de vida, acesso a atenção básica e especializada, transporte acessível, lazer, rede familiar e social |

Exemplo narrativo: uma família pode preferir uma cidade de porte médio quando os filhos são pequenos e posteriormente considerar uma cidade maior em função de oportunidades educacionais ou serviços especializados. Uma pessoa aposentada pode valorizar menor custo de moradia, mas também precisa considerar acesso à saúde e à rede de apoio. Essas possibilidades são hipóteses, não recomendações universais.

Não atribuir pesos por faixa etária como se refletissem preferências observadas. Caso sejam usados cenários com ponderação multicritério, deixar os pesos explícitos como escolhas ilustrativas, testar como alterações nos pesos mudam a comparação e, idealmente, permitir ao público escolher suas prioridades. Distinguir indicadores das cidades de satisfação individual e preferências declaradas.

Status: ideia prioritária para investigação, ainda sem resultados.

## Ficha para novas pautas

- Pergunta de pesquisa:
- Relevância nacional:
- Cidades/recortes candidatos:
- Fontes e períodos:
- Indicadores e limitações:
- Visualizações:
- Imagens e licenças:
- Hipóteses a testar:
- Status: ideia / pesquisa / análise / roteiro / produção / publicado.
