# ESCOLA ESTADUAL GOVERNADOR MILTON CAMPOS
**CURSO TÉCNICO EM ANÁLISE E DESENVOLVIMENTO DE SISTEMAS | FEIRA TÉCNICA 2026**

# RELATÓRIO FINAL DO PROJETO: UAI BORA

| Campo | Preenchimento / Identificação do Projeto |
| :--- | :--- |
| **Instituição** | Escola Estadual Governador Milton Campos |
| **Curso** | Técnico em Análise e Desenvolvimento de Sistemas |
| **Disciplina / evento** | Feira Técnica de 2026 |
| **Professor / orientador** | Mizael Souto |
| **Identificação da equipe** | Projeto Uai Bora; sem número ou nome adicional de grupo |
| **Integrantes** | Ana Clara dos Anjos Lima; Gabriel Cavaleiro; João Pedro Miranda; Isaac Matos; Rebeca Arcanjo; Camily Anitta; Jose Tadeu |
| **Projeto** | Uai Bora: plataforma de descoberta de eventos, cultura e lazer em Belo Horizonte |
| **Repositório** | https://github.com/Anaclaradosanjos/uai-bora |
| **Aplicação publicada** | https://uai-bora.vercel.app/ |
| **Vídeo de apresentação** | Não há vídeo. A equipe informou que não será produzido. |
| **Local e entrega** | Belo Horizonte - MG, 30 de novembro de 2026 |
| **Base desta versão** | Código b3e608f; telas e verificações consultadas em 25 de novembro de 2026 |

Este documento descreve o estado observado do projeto, distingue implementação de validação e identifica pendências. Os nomes, as responsabilidades e os dados acadêmicos foram informados por Ana Clara dos Anjos Lima e confirmados na preparação do relatório. As fotografias dos integrantes foram dispensadas pela equipe; o anexo reúne somente telas reais da aplicação.

<!-- quebra -->

## SUMÁRIO

- 1 INTRODUÇÃO E VISÃO DO PRODUTO — página 4 do PDF
- 1.1 Apresentação do projeto — página 4 do PDF
- 1.2 Contexto e problema — página 4 do PDF
- 1.3 Justificativa e recorte — página 4 do PDF
- 1.4 Visão do produto — página 4 do PDF
- 1.5 Escopo e exclusões — página 4 do PDF
- 2 EMBASAMENTO — página 5 do PDF
- 2.1 Fundamentação adotada — página 5 do PDF
- 2.2 Tipo de software e de ambiente — página 5 do PDF
- 2.3 O que a fundamentação determina no produto — página 5 do PDF
- 2.4 Limites — página 5 do PDF
- 3 OBJETIVOS, PERSONAS E CENÁRIOS — página 5 do PDF
- 4 RECURSOS E BACKLOG DO PRODUTO — página 6 do PDF
- 5 REQUISITOS DO AMBIENTE — página 6 do PDF
- 5.1 Requisitos funcionais — página 6 do PDF
- 5.2 Requisitos não funcionais e verificação — página 6 do PDF
- 5.3 Acessibilidade — página 7 do PDF
- 5.4 Privacidade e regras de negócio — página 7 do PDF
- 6 EQUIPE, TECNOLOGIAS E ARQUITETURA — página 7 do PDF
- 6.1 Equipe e papéis — página 7 do PDF
- 6.2 Linguagens e tecnologias — página 8 do PDF
- 6.3 Arquitetura e serviços — página 8 do PDF
- 6.4 Implantação e hospedagem — página 9 do PDF
- 6.5 Telas da aplicação — página 10 do PDF
- 7 CRONOGRAMA E DEVOPS — página 13 do PDF
- 7.1 Estrutura de trabalho e responsabilidades — página 13 do PDF
- 7.2 Agrupamentos, cronograma e marcos — página 13 do PDF
- 7.3 Práticas de DevOps e validação — página 14 do PDF
- 8 QUADRO DE COERÊNCIA — página 14 do PDF
- 9 CONSIDERAÇÕES FINAIS — página 15 do PDF
- 9.1 Como saber se o produto cumpre o objetivo — página 15 do PDF
- 9.2 Limitações e riscos — página 15 do PDF
- 9.3 Próximo passo — página 15 do PDF
- 10 CONCLUSÃO DO GRUPO — página 15 do PDF
- 10.1 Processo investigativo e registros — página 15 do PDF
- 10.2 Integração curricular e domínio do conteúdo — página 15 do PDF
- 10.3 Desenvolvimento e qualidade do trabalho — página 15 do PDF
- 10.4 Impacto social, ética e sustentabilidade — página 15 do PDF
- 10.5 Apresentação e comunicação — página 16 do PDF
- 10.6 Colaboração e autoavaliação — página 16 do PDF
- 11 HISTÓRICO DE REVISÕES — página 16 do PDF
- REFERÊNCIAS — página 17 do PDF
- DECLARAÇÕES — página 18 do PDF
- ANEXO A - TELAS DA APLICAÇÃO — página 19 do PDF

<!-- quebra -->

## RESUMO

O Uai Bora é uma aplicação web voltada à descoberta de eventos, cultura e lazer em Belo Horizonte, com prioridade editorial para atividades gratuitas. O projeto procura reunir informações de lugares e eventos em uma interface identificada com a cidade, utilizando tons de vinho e terracota, fotografias dos locais e uma capivara como mascote. O produto oferece busca, filtros, informações de funcionamento, relação entre lugares e eventos, mapa e participação da comunidade. O desenvolvimento utiliza Next.js, React, TypeScript, Tailwind CSS e Supabase, com publicação na Vercel e código armazenado no GitHub. Para a Feira Técnica, uma pesquisa pública em Google Forms, acessada por QR code, recolhe nome e indicações de um lugar gratuito e um pago, acompanhadas dos motivos da escolha. A implementação inclui recursos de conta, favoritos, avaliações e moderação, mas o login Google ainda depende de configuração externa e o administrador de apresentação permanece restrito ao ambiente local. O relatório apresenta o produto existente, a distribuição real de responsabilidades, as evidências disponíveis e os próximos passos, sem atribuir resultados de impacto social ou de uso que não foram medidos.

## 1 INTRODUÇÃO E VISÃO DO PRODUTO

### 1.1 Apresentação do projeto

O Uai Bora foi desenvolvido para aproximar pessoas das possibilidades de cultura e lazer de Belo Horizonte. A aplicação reúne lugares e eventos, apresenta dados úteis para planejar uma visita e utiliza uma linguagem visual mineira, com a capivara oficial do projeto. A proposta é de Ana Clara dos Anjos Lima; o desenvolvimento do código foi realizado por Ana Clara e João Pedro Miranda, com as demais contribuições descritas na seção 6.1. O código e o site publicados constituem as fontes principais desta descrição técnica (LIMA et al., 2026).

Repositório no GitHub: https://github.com/Anaclaradosanjos/uai-bora

Aplicação publicada: https://uai-bora.vercel.app/

### 1.2 Contexto e problema

Informações necessárias para escolher um passeio podem estar distribuídas entre páginas de espaços culturais, portais de divulgação e serviços de mapas. A proposta do projeto parte da necessidade de apresentar, em um mesmo percurso de consulta, o que existe no local, onde fica, como funciona e se a entrada é gratuita ou paga. Essa necessidade é uma hipótese de produto adotada pela equipe, e não o resultado de uma pesquisa estatística representativa da população de Belo Horizonte.

### 1.3 Justificativa e recorte

O recorte territorial concentra a curadoria em Belo Horizonte. O recorte econômico prioriza atividades gratuitas e admite entrada paga em festivais e feiras, conforme a validação presente no código. A reunião de dados de funcionamento, fontes oficiais, categorias e públicos pretende reduzir o esforço necessário para planejar um passeio. A utilidade dessa organização pode ser observada por tarefas de navegação, mas seu efeito sobre a participação cultural ainda precisa ser medido com usuários.

### 1.4 Visão do produto

O produto é um catálogo cultural participativo acessível pelo navegador. Seus usuários pretendidos são moradores, visitantes e pessoas que procuram passeios de baixo custo ou opções adequadas aos próprios interesses. A razão de uso proposta é encontrar informações organizadas e relacionar um lugar aos eventos que ocorrem nele, sem depender de uma instalação de aplicativo.

Em uma formulação de visão de produto: para pessoas que desejam descobrir Belo Horizonte e precisam organizar suas opções de lazer, o Uai Bora é uma plataforma web que reúne eventos e lugares com busca, informações de visita e participação da comunidade. Seu diferencial pretendido é combinar a prioridade por atividades gratuitas, o recorte local e uma identidade visual própria. Essa frase registra a proposta do projeto, sem afirmar exclusividade de mercado.

### 1.5 Escopo e exclusões

O escopo implementado abrange consulta do catálogo, pesquisa textual, filtros, detalhes, relação entre evento e lugar, mapa, páginas de conta e perfil, favoritos, avaliações moderadas, cadastro para análise e pesquisa da feira. A administração existente é uma solução local de apresentação. A integração de inteligência artificial aparece como recurso futuro, com aviso de desenvolvimento. Venda de ingressos, pagamentos, reservas próprias, recomendação por IA, avaliação de impacto social e sincronização automática entre Google Forms e Supabase não integram a entrega demonstrada.

## 2 EMBASAMENTO

### 2.1 Fundamentação adotada

A fundamentação de domínio é a organização de informações culturais verificáveis: localização, funcionamento, preço, público e fonte de consulta. Os scripts de curadoria utilizam páginas de divulgação e visitação, como o Portal Oficial de Belo Horizonte e as normas de visitação do CCBB. A interface conserva links de origem e avisa que horários e programação podem mudar. O relatório utiliza essas páginas como referências de conteúdo presentes no projeto, sem pressupor que todos os seus dados tenham sido novamente confirmados em 25 de novembro (BELO HORIZONTE; CENTRO CULTURAL BANCO DO BRASIL).

### 2.2 Tipo de software e de ambiente

Trata-se de uma aplicação web com componentes de interface executados no navegador e rotas de servidor responsáveis por consultas e validações. O Supabase fornece autenticação e banco relacional PostgreSQL. A produção é hospedada na Vercel, a partir do repositório GitHub. Google Maps e Google Forms são serviços externos acionados pelo percurso do usuário. A estrutura do relatório segue o material Projeto_304 disponibilizado pelo professor Mizael Souto (SOUTO).

### 2.3 O que a fundamentação determina no produto

A prioridade pelo acesso cultural aparece na identificação visual de gratuidade e na regra que restringe entradas pagas a categorias de festivais e feiras. A necessidade de informação verificável aparece nos horários e nos links de fonte dos detalhes. O contexto local determina a busca por bairros de Belo Horizonte, as fotografias da cidade e a linguagem da marca. A participação comunitária determina os fluxos de sugestão e moderação, enquanto a minimização de dados limita a pesquisa da feira ao nome e às respostas solicitadas.

### 2.4 Limites

O uso de uma fonte oficial não elimina a necessidade de atualização periódica. A exibição de “entrada a confirmar” é mais adequada do que a atribuição de gratuidade sem comprovação. Não foram identificados estudo comparativo de mercado, entrevistas formais arquivadas, amostra representativa ou avaliação quantitativa de usabilidade. As personas e as metas descritas a seguir são instrumentos de projeto, não resultados de pesquisa com pessoas reais.

## 3 OBJETIVOS, PERSONAS E CENÁRIOS

O objetivo geral é facilitar a descoberta e o planejamento de atividades culturais e de lazer em Belo Horizonte, com prioridade para opções gratuitas e informações organizadas de visita.

**Tabela 1 - Objetivos específicos e verificação proposta**
| Código | Objetivo | Evidência ou verificação |
| :--- | :--- | :--- |
| OE1 | Permitir encontrar lugares e eventos de BH | Executar busca e filtros e abrir um resultado do catálogo |
| OE2 | Apoiar o planejamento da visita | Consultar preço, horários, endereço, fonte e relação entre evento e lugar |
| OE3 | Possibilitar participação e organização pessoal | Examinar fluxos de sugestões, favoritos, perfil e avaliações, respeitando autenticação e moderação |
| OE4 | Recolher descobertas dos visitantes da feira | Abrir a pesquisa por QR, responder os campos obrigatórios e consultar os envios na conta da equipe |
| OE5 | Preservar identidade e acesso em telas menores | Inspecionar a composição responsiva e a disponibilidade da aplicação publicada |
*Fonte: elaborado pela equipe a partir do código e dos objetivos do projeto (2026).*

**Tabela 2 - Personas de projeto e cenários**
| Código | Perfil fictício | Necessidade | Cenário de uso |
| :--- | :--- | :--- | :--- |
| P1 | Morador que procura cultura gratuita | Escolher um passeio compatível com orçamento e interesse | Filtra atividades gratuitas, abre um local e confere funcionamento e próximos eventos |
| P2 | Visitante que conhece pouco a cidade | Localizar um passeio e organizar o deslocamento | Pesquisa um bairro e abre o destino no Google Maps |
| P3 | Pessoa cadastrada que compartilha descobertas | Guardar opções e contribuir com a comunidade | Favorita um item, envia sugestão e acompanha a moderação |
| P4 | Visitante do estande da Feira Técnica | Compartilhar duas experiências de lazer | Escaneia o QR e informa um lugar gratuito e um pago, com justificativas |
| P5 | Integrante responsável pela curadoria | Revisar e organizar o conteúdo publicado | Utiliza o painel local para analisar cadastros e consulta a pesquisa no Google Forms |
*Fonte: perfis fictícios formulados para representar os fluxos implementados (2026).*

Os cenários partem de tarefas observáveis. P1 e P2 podem consultar o catálogo sem criar conta. P3 representa funcionalidades que exigem autenticação; sua validação completa depende de uma conta disponível e do provedor configurado. P4 utiliza um formulário independente do servidor local. P5 corresponde à administração de apresentação e não a um painel público pronto para operação por vários administradores.

## 4 RECURSOS E BACKLOG DO PRODUTO

Os códigos de histórias e recursos foram organizados retrospectivamente para tornar a entrega rastreável. Não se afirma que essas identificações já existiam durante todo o desenvolvimento. “Implementado” significa presença no código; “observado” indica evidência de navegação ou verificação indicada neste relatório.

**Tabela 3 - Histórias, recursos e agrupamentos de trabalho**
| História | Necessidade da pessoa usuária | Recurso | Estado e agrupamento |
| :--- | :--- | :--- | :--- |
| US01 | Como visitante, encontrar opções em BH | R01 - Catálogo, busca e filtros | Observado no site; S1 e S3 |
| US02 | Como visitante, planejar a visita | R02 - Detalhes, horários, preço e fonte | Observado no site; S1 |
| US03 | Como visitante, conhecer eventos de um local | R03 - Associação entre lugar e evento | Observado nos detalhes do CCBB; S1 |
| US04 | Como visitante, localizar um destino | R04 - Busca por endereço ou bairro no mapa | Observado com Pampulha; S1 |
| US05 | Como pessoa cadastrada, guardar interesses e favoritos | R05 - Conta, perfil e favoritos | Implementado; login Google pendente; S1 |
| US06 | Como pessoa cadastrada, contribuir com o catálogo | R06 - Sugestões, cadastros e avaliações | Implementado com análise; validação autenticada atual limitada; S1 |
| US07 | Como curador, analisar o que será publicado | R07 - Administração e moderação | Implementado e restrito ao ambiente local; S1 e S2 |
| US08 | Como visitante da feira, colaborar sem criar conta | R08 - Pesquisa pública e QR code | Google Forms publicado e QR acessível; S2 |
| US09 | Como pessoa no celular, navegar com conforto | R09 - Composição responsiva | Ajustes registrados e telas disponíveis; S3 |
*Fonte: elaborado pela equipe a partir das rotas, componentes e histórico Git (2026).*

A prioridade funcional começa pela consulta sem conta, segue para detalhes e localização e depois alcança as contribuições autenticadas. O próximo backlog proposto, sem prazo confirmado, inclui ativar e validar o login Google, adotar armazenamento persistente para fotos enviadas na nuvem, substituir o acesso administrativo de apresentação por contas individuais e testar acessibilidade com usuários. A IA permanece em uma etapa futura e não é apresentada como uma recomendação já disponível.

## 5 REQUISITOS DO AMBIENTE

### 5.1 Requisitos funcionais

**Tabela 4 - Requisitos funcionais rastreáveis**
| Código | Área e requisito | Serviço ou módulo | Grupo |
| :--- | :--- | :--- | :--- |
| RF01 | Consultar somente o catálogo publicamente disponível | Rotas de catálogo e consultas de lugares e eventos | S1 |
| RF02 | Buscar texto e filtrar por entrada, público e período | Descoberta e normalização das informações | S1 / S3 |
| RF03 | Mostrar detalhes, funcionamento, preço, endereço e fonte quando cadastrados | Cards e janela de detalhes | S1 |
| RF04 | Relacionar evento ao lugar e apresentar os eventos associados | Identificadores place_id e telas de detalhes | S1 |
| RF05 | Pesquisar mapa por destino ou bairro e oferecer localização mediante permissão | BhMap e Google Maps | S1 |
| RF06 | Restringir favoritos, avaliações e contribuições à pessoa autenticada | Conta, perfil e políticas de acesso do Supabase | S1 |
| RF07 | Guardar favoritos vinculados à autoria e permitir sua remoção | useCommunity e uaibora_favorites | S1 |
| RF08 | Encaminhar sugestões e novos cadastros à análise | Formulários, rotas de cadastro e moderação | S1 |
| RF09 | Aprovar ou retirar publicações e moderar avaliações | Painel e ponte administrativa no servidor | S1 / S2 |
| RF10 | Recolher nome e as duas respostas da pesquisa e oferecer QR público | Google Forms, página da feira e cartaz | S2 |
*Fonte: elaborado pela equipe com base na implementação (2026).*

### 5.2 Requisitos não funcionais e verificação

**Tabela 5 - Requisitos não funcionais**
| Código | Requisito | Forma de verificação e limite |
| :--- | :--- | :--- |
| RNF01 | Adaptar a interface a diferentes larguras | CSS responsivo e revisão registrada em 320, 390, 430 e 768 pixels; não equivale a testar todos os aparelhos |
| RNF02 | Preservar autoria e restringir dados privados | Políticas RLS, verificação de usuário e rotas administrativas; não constitui auditoria completa de segurança |
| RNF03 | Informar indisponibilidade sem simular sucesso | Tratamento de falhas de consulta e envio nos formulários e nas rotas |
| RNF04 | Manter rastreabilidade e uma versão publicável | Git, arquivo de dependências e build de produção; sem garantia contratual de disponibilidade |
| RNF05 | Facilitar navegação por teclado e leitura da interface | HTML semântico, nomes de controles, foco visível, contraste e respeito a movimento reduzido; sem certificação WCAG |
| RNF06 | Separar configurações e credenciais do código publicado | .env.local ignorado pelo Git e variáveis de ambiente na hospedagem; sem divulgar valores no relatório |
*Fonte: elaborado pela equipe a partir do código, dos scripts de verificação e dos registros disponíveis (2026).*

### 5.3 Acessibilidade

**Tabela 6 - Barreiras consideradas e respostas existentes**
| Barreira | Resposta identificada | Requisito relacionado |
| :--- | :--- | :--- |
| Uso sem mouse | Link para pular ao conteúdo, botões semânticos, foco visível e fechamento de diálogo | RNF05 |
| Informações apenas por cor | Texto de gratuidade, preço a confirmar e categoria, além de selos visuais | RF02 / RF03 / RNF05 |
| Dificuldade de leitura em telas estreitas | Reorganização de texto e imagem, tamanhos de controles e rolagem própria dos cards | RNF01 |
| Uso sem localização autorizada | Pesquisa manual por lugar, endereço ou bairro | RF05 |
| Desconforto com movimento | Regra CSS para reduzir animações conforme preferência do navegador | RNF05 |
*Fonte: elaborado pela equipe por inspeção da interface e das folhas de estilo (2026).*

### 5.4 Privacidade e regras de negócio

O catálogo publicado é acessível a visitantes. O banco utiliza políticas de segurança por linha, conhecidas como RLS, para separar registros pessoais e operações autenticadas. Favoritos são associados ao usuário. Avaliações têm autoria e situação de moderação; as informações exibidas no perfil precisam ser compreendidas antes do envio. As regras de cadastro validam tamanho de texto, endereços HTTPS, datas e categorias; a indicação de entrada paga é permitida na curadoria somente para festivais e feiras.

A pesquisa pública informa a finalidade do uso do nome e das respostas. O QR atual leva ao Google Forms, cujas respostas e planilha permanecem na conta da equipe; elas não são automaticamente copiadas ao Supabase. A busca de mapa envia ao Google o destino pesquisado ou, somente após permissão, a posição utilizada. Não se afirma conformidade jurídica integral: política de privacidade, prazo de retenção, procedimento de exclusão e responsabilidades operacionais ainda devem ser formalizados antes de ampliar o uso público.

## 6 EQUIPE, TECNOLOGIAS E ARQUITETURA

### 6.1 Equipe e papéis

**Tabela 7 - Participações informadas pela equipe**
| Integrante | Contribuição informada |
| :--- | :--- |
| Ana Clara dos Anjos Lima | Autoria da ideia e desenvolvimento do código, com decisões sobre identidade, experiência e evolução do produto |
| João Pedro Miranda | Desenvolvimento do código em conjunto com Ana Clara |
| Isaac Matos | Ideias e apoio à execução do projeto |
| Camily Anitta | Ideias e apoio à execução do projeto |
| Rebeca Arcanjo | Responsabilidade pela apresentação do projeto na Feira Técnica |
| Gabriel Cavaleiro | Responsabilidade pela apresentação do projeto na Feira Técnica |
| Jose Tadeu | Responsabilidade pela apresentação do projeto na Feira Técnica |
*Fonte: informações fornecidas por Ana Clara dos Anjos Lima na preparação do relatório (2026).*

Essa distribuição não atribui programação a quem atuou na apresentação ou no apoio. Não foram fornecidos registros individuais de horas nem divisão de módulos entre os dois desenvolvedores. A orientação é identificada como Mizael Souto, sem acréscimo de titulação não informada. A responsabilidade pela apresentação é registrada como atribuição da equipe; o documento não inventa relatos de uma exposição já concluída.

### 6.2 Linguagens e tecnologias

**Tabela 8 - Tecnologias verificadas no projeto**
| Camada | Tecnologia e versão verificada | Uso e justificativa |
| :--- | :--- | :--- |
| Aplicação web | Next.js 16.4.6 e React 19.3.0 | Rotas, componentes, renderização e integração entre interface e servidor |
| Linguagens | TypeScript 5.9.3, JavaScript, CSS e SQL | Tipagem, scripts, identidade visual e estrutura e permissões do banco |
| Estilo | Tailwind CSS 4.3.3 e folhas CSS próprias | Base de estilos e regras específicas de composição e responsividade |
| Dados e autenticação | Supabase JS 2.119.0 e Supabase SSR 0.12.7 | Acesso ao PostgreSQL, sessão e autenticação com regras de acesso |
| QR code | qrcode 1.5.4 | Geração da imagem que aponta para a pesquisa pública |
| Imagens | sharp, presente no ambiente de dependências | Conversão e ajuste de fotografias nos scripts e na rota de envio local |
| Versionamento | Git e GitHub | Histórico, recuperação da pasta e repositório pertencente à autora |
| Hospedagem | Vercel | Publicação da main e build automatizado por integração com GitHub |
| Serviços externos | Google Maps e Google Forms | Localização de destinos e pesquisa da feira; sem chave de pagamento exposta no código |
| Ferramentas de apoio | Antigravity e Codex/ChatGPT | Ambiente e assistência de IA declarados pela equipe |
*Fonte: package.json, package-lock.json, código e serviços observados (2026).*

As versões informadas correspondem às dependências verificadas, e não a uma recomendação de atualização. O projeto foi publicado em escopo Hobby na Vercel. Não foram apresentados contratos ou faturas que permitam estimar um custo mensal total. Limites gratuitos de serviços externos não são tratados como garantia permanente de gratuidade. Algumas documentações antigas ainda descrevem uma apresentação local e dados demonstrativos; o código atual, os scripts editoriais e a aplicação publicada prevalecem nesta análise.

### 6.3 Arquitetura e serviços

**Figura 1 - Arquitetura observada do Uai Bora**
![Tela ou diagrama do Uai Bora](anexos/diagramas/arquitetura.png)
*Fonte: elaborado pela equipe a partir das rotas, componentes e integrações do repositório (2026).*

O navegador apresenta as telas em React e utiliza tanto rotas do Next.js quanto o cliente do Supabase, conforme a operação. O servidor valida sessões e entradas nas rotas de cadastro. O PostgreSQL mantém lugares, eventos, sugestões, favoritos, perfis e avaliações. O acesso direto do navegador também depende das políticas RLS. Google Maps e Google Forms são serviços externos, acionados por incorporação ou link, sem compartilhar o mesmo banco da aplicação.

**Tabela 9 - Módulos e conexões reais**
| Módulo | Responsabilidade | Conversa com |
| :--- | :--- | :--- |
| DiscoveryHome e DiscoveryCard | Catálogo, busca, filtros, seleção e exibição de itens | useCatalog, useCommunity e janelas de detalhes |
| useCatalog e rotas /api/lugares e /api/eventos | Consultar itens e receber cadastros autenticados | Cliente Supabase, validadores e tabelas de catálogo |
| Conta, perfil e comunidade | Sessão, interesses, favoritos, sugestões e avaliações | Supabase Auth, perfis e tabelas de participação |
| Painel administrativo | Revisar publicações e operar moderação local | Cookie assinado, rotas de administração e funções protegidas do banco |
| BhMap | Pesquisar destinos e oferecer localização mediante permissão | Navegador e Google Maps |
| Feira Técnica e cartaz | Apresentar pesquisa pública, QR e downloads | Google Forms; painel consulta envios anteriores separadamente |
*Fonte: elaborado pela equipe por inspeção dos arquivos em src e das migrações (2026).*

### 6.4 Implantação e hospedagem

A aplicação está publicada em https://uai-bora.vercel.app/ e vinculada à main de https://github.com/Anaclaradosanjos/uai-bora. A integração da Vercel executa o build após atualizações do repositório. As variáveis públicas necessárias ao cliente Supabase são configuradas na hospedagem; segredos administrativos não devem receber prefixo de exposição ao navegador. O acesso de apresentação foi desativado na produção. O banco não é criado novamente a cada publicação: as migrações registram a evolução de uma instância já configurada.

### 6.5 Telas da aplicação

As figuras 2 a 5 apresentam quatro percursos principais. As telas foram capturadas da aplicação publicada em 25 de novembro de 2026, em modo visitante. Os recortes exibem regiões das capturas originais para preservar a legibilidade, sem modificar a interface. O Anexo A reúne também entrada, detalhes do lugar, mapa e cartaz. Os itens apresentados são registros do catálogo naquele momento, e não garantia de realização futura dos eventos.

**Figura 2 - Página inicial e identidade visual**
![Tela ou diagrama do Uai Bora](anexos/telas/02-inicio.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026.*

A página inicial apresenta a proposta da plataforma, a fotografia da Pampulha, a capivara e os destinos de navegação. O usuário pode seguir para eventos, lugares, mapa ou pesquisa da Feira Técnica.

**Figura 3 - Catálogo de eventos e filtros**
![Tela ou diagrama do Uai Bora](anexos/telas/03-eventos.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026.*

O catálogo oferece filtros de entrada, público e período, além da ordenação. Os cards encaminham aos detalhes e identificam a condição de preço cadastrada.

**Figura 4 - Exploração de lugares de Belo Horizonte**
![Tela ou diagrama do Uai Bora](anexos/telas/04-lugares.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026.*

A exploração de lugares reúne espaços reais, apresenta seus endereços e permite abrir a ficha de funcionamento e os eventos associados.

**Figura 5 - Convite para a pesquisa da Feira Técnica**
![Tela ou diagrama do Uai Bora](anexos/telas/07-feira-tecnica.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026.*

A página da feira oferece o formulário público e o QR code. O visitante pode responder usando dados móveis ou Wi-Fi, sem depender do computador do estande.

## 7 CRONOGRAMA E DEVOPS

### 7.1 Estrutura de trabalho e responsabilidades

**Tabela 10 - Estrutura analítica do trabalho**
| Pacote | Conteúdo | Responsabilidade informada |
| :--- | :--- | :--- |
| E1 | Ideia, recorte cultural e decisões de produto | Ana Clara dos Anjos Lima |
| E2 | Implementação, integrações e ajustes do código | Ana Clara dos Anjos Lima e João Pedro Miranda |
| E3 | Ideias e apoio à execução | Isaac Matos e Camily Anitta |
| E4 | Preparação e apresentação para a Feira Técnica | Rebeca Arcanjo, Gabriel Cavaleiro e Jose Tadeu |
| E5 | Sistematização das evidências e do relatório | Ana Clara como informante dos dados, com apoio de Codex/ChatGPT; revisão final pela equipe proposta |
*Fonte: responsabilidades informadas pela equipe e preparação deste documento (2026).*

Não há documentação de horas individuais que permita comprovar equilíbrio quantitativo de carga. Por isso, o relatório preserva a distribuição real informada e propõe revisão coletiva, sem repartir retroativamente a programação de modo artificial.

### 7.2 Agrupamentos, cronograma e marcos

**Tabela 11 - Agrupamentos retrospectivos e etapa de entrega**
| Grupo | Período com evidência | Meta registrada | Responsáveis e limite da informação |
| :--- | :--- | :--- | :--- |
| S1 | 16/11/2026 | Reconstrução do projeto, catálogo, identidade e comunidade | Desenvolvimento atribuído a Ana Clara e João Pedro; histórico não reparte cada tarefa individualmente |
| S2 | 17/11/2026 | Pesquisa da feira, QR público e ajuste do retorno após sugestão | Núcleo de desenvolvimento; distribuição individual por commit não inferida |
| S3 | 23/11/2026 | Recuperação, novo repositório, publicação e revisão responsiva | Registros de desenvolvimento e implantação; apoio de IA declarado |
| S4 | 25 a 30/11/2026 | Capturas, relatório e entrega acadêmica | Relatório preparado com informações de Ana Clara; apresentação atribuída a Rebeca, Gabriel e Jose; entrega em 30/11 é prevista |
*Fonte: datas do histórico Git, registros de preparação e prazo informado pela equipe (2026).*

O histórico também contém commits de março e abril de 2026. Esses registros não permitem reconstruir um planejamento completo daquele período. S1 a S4 são uma organização retrospectiva para o relatório e não comprovam a adoção formal de Scrum ou a realização de cerimônias de sprint.

**Tabela 12 - Cronograma sintético por período**
| Atividade | 16/11 | 17/11 | 23/11 | 25/11 | 26 a 30/11 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Implementação e consolidação | X | X |  |  |  |
| Pesquisa e QR da feira |  | X |  |  |  |
| Recuperação e publicação |  |  | X |  |  |
| Revisão de celular |  |  | X |  |  |
| Capturas e relatório |  |  |  | X | Revisão prevista |
| Apresentação e entrega |  |  |  |  | Responsabilidade / prazo informado |
*Fonte: cronologia comprovada e atividades previstas explicitamente identificadas (2026).*

Os marcos verificáveis são a consolidação de 16/11, a integração da feira em 17/11, a publicação e os ajustes móveis em 23/11 e as capturas em 25/11. A entrega de 30/11 é um compromisso informado, não uma atividade considerada concluída antecipadamente. Não foi fornecido calendário da apresentação no estande.

### 7.3 Práticas de DevOps e validação

O projeto utiliza histórico Git, arquivo de versões de dependências, scripts de verificação e publicação pela Vercel. A passagem de uma branch de desenvolvimento para a main foi preservada em merge, e o novo repositório pessoal mantém o histórico. A recuperação da pasta a partir do GitHub demonstra a utilidade do versionamento, mas o arquivo de ambiente dependeu de uma cópia local protegida; segredos e uploads não são recuperados pelo Git.

O build de produção foi aprovado na revisão de 23/11, com compilação TypeScript e geração das rotas. Há scripts que verificam validação, acesso, QR e apresentação, mas a existência desses arquivos não comprova uma suíte integral executada em toda alteração. Na consulta de preparação de 25/11, a API de autenticação respondeu e informou o Google como desativado. As oito telas do anexo foram obtidas no site público. Não foram executados testes de carga ou auditoria de acessibilidade. Não se documentam ambiente de homologação separado, janela formal de publicação ou esteira completa de testes no GitHub Actions.

## 8 QUADRO DE COERÊNCIA

**Tabela 13 - Coerência entre objetivos, perfis, funcionalidades e requisitos**
| Objetivo | Personas | Histórias e recursos | Requisitos | Camada / serviço | Grupo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| OE1 | P1 / P2 | US01 / R01 | RF01, RF02; RNF01, RNF03 | Catálogo, filtros e Supabase | S1 / S3 |
| OE2 | P1 / P2 | US02, US03, US04 / R02, R03, R04 | RF03, RF04, RF05; RNF05 | Detalhes, relação entre dados e Google Maps | S1 |
| OE3 | P3 / P5 | US05, US06, US07 / R05, R06, R07 | RF06, RF07, RF08, RF09; RNF02, RNF03, RNF06 | Auth, participação, RLS e moderação local | S1 / S2 |
| OE4 | P4 / P5 | US08 / R08 | RF10; RNF02, RNF03 | Pesquisa no Google Forms e QR público | S2 |
| OE5 | P1 / P2 / P3 / P4 | US09 / R09 e apresentação dos demais recursos | RNF01, RNF04, RNF05, RNF06 | Interface, GitHub e Vercel | S3 / S4 |
*Fonte: elaborado pela equipe para rastrear a implementação descrita (2026).*

O primeiro percurso do backlog é a consulta do catálogo: OE1 corresponde a P1 e P2, à história US01, ao recurso R01 e aos requisitos RF01 e RF02. A fundamentação aparece no filtro de gratuidade e na organização por público. O percurso segue para OE2, que agrega informações de fonte, funcionamento e localização. Todos os códigos de objetivos, personas, histórias, recursos e requisitos utilizados no relatório estão relacionados na tabela; as limitações de comprovação de funcionamento são discutidas na seção 9.2.

## 9 CONSIDERAÇÕES FINAIS

### 9.1 Como saber se o produto cumpre o objetivo

Uma avaliação proposta consiste em solicitar a usuários que encontrem uma atividade gratuita, consultem um horário, abram o evento associado a um lugar e localizem o destino no mapa. A equipe pode registrar conclusão, dúvidas, erros e tempo das tarefas, com consentimento. Na feira, pode observar abertura do QR e clareza das duas perguntas. Esses indicadores são propostas de verificação: não há amostra ou resultados quantitativos apresentados neste relatório.

### 9.2 Limitações e riscos

O login Google não está ativado no Supabase na consulta de 25/11, embora exista código de integração. O painel administrativo de apresentação não está disponível para operar remotamente na produção. Os uploads atuais utilizam a pasta local public/uploads e precisam de armazenamento persistente antes de serem tratados como recurso pronto na nuvem. O Google Forms não sincroniza automaticamente com o banco do site. Horários, preços e programação demandam revisão editorial. Não há comprovação de pesquisa representativa, testes com usuários, métricas de impacto, cobertura integral de acessibilidade ou balanceamento de carga individual. O lint também possui apontamentos anteriores de regras de React, sem impedir o build aprovado; corrigi-los integra o trabalho técnico futuro.

### 9.3 Próximo passo

A prioridade proposta é concluir a configuração de autenticação e validar os fluxos com contas reais, antes de ampliar a participação pública. Em seguida, devem ser preparados armazenamento de imagens na nuvem, administração com contas individuais, política de privacidade e rotina de atualização do catálogo. A equipe também pode realizar uma rodada pequena de testes de tarefas e registrar as conclusões para orientar o backlog.

## 10 CONCLUSÃO DO GRUPO

### 10.1 Processo investigativo e registros

Há registros técnicos em commits, migrações, scripts de curadoria, documentação e capturas. A pesquisa da Feira Técnica constitui um instrumento criado para recolher descobertas do público, mas não é apresentada como uma investigação representativa já concluída. O relatório não divulga nomes ou respostas de participantes. A evidência está nas seções 2, 7 e no Anexo A.

### 10.2 Integração curricular e domínio do conteúdo

O projeto articula interface, lógica de programação, validação de dados, banco relacional, autenticação, permissões e implantação. A relação entre eventos e lugares exemplifica modelagem de dados; os formulários e a RLS exemplificam validação e controle de acesso. A arquitetura e a tabela de tecnologias documentam esses vínculos nas seções 5 e 6, sem atribuir domínio individual não demonstrado a todos os integrantes.

### 10.3 Desenvolvimento e qualidade do trabalho

O produto possui identidade própria, componentes reutilizáveis, rotas de consulta e cadastro, publicação e revisão de celular. O build aprovado e as telas reais constituem evidências de entrega. As pendências de autenticação, uploads, administração remota e testes são explicitadas, em vez de serem ocultadas. As seções 6, 7 e 9 permitem avaliar a qualidade do estado efetivamente alcançado.

### 10.4 Impacto social, ética e sustentabilidade

A prioridade por passeios gratuitos procura favorecer a descoberta de possibilidades culturais de menor custo. A indicação de fonte e a moderação procuram reduzir informações inadequadas, e o modo visitante evita exigir cadastro para consultar o catálogo. Essas escolhas representam intenção social e decisões do produto; não foram medidos aumento de participação cultural, redução de desigualdades ou benefícios ambientais. Privacidade e dependência de serviços externos permanecem pontos de atenção das seções 5.4 e 9.2.

### 10.5 Apresentação e comunicação

A linguagem visual com fotografias de Belo Horizonte e capivara apoia a identificação do projeto. O QR e a pesquisa pública oferecem um ponto de interação no estande. Rebeca, Gabriel e Jose foram indicados como responsáveis pela apresentação. Não há vídeo a ser anexado, conforme decisão da equipe, e não se inventam relatos de avaliação por visitantes. As figuras e o Anexo A documentam os materiais disponíveis para a comunicação.

### 10.6 Colaboração e autoavaliação

A colaboração reuniu atribuições distintas. Ana Clara concebeu o produto e programou com João Pedro. Isaac e Camily contribuíram com ideias e apoio à execução. Rebeca, Gabriel e Jose assumiram a apresentação. A declaração de uso de IA reconhece o apoio recebido e não substitui a identificação das contribuições humanas. A equipe reconhece, como aprendizado a partir do estado do projeto, a necessidade de manter registros, separar credenciais do código e verificar as diferenças entre funcionar localmente e funcionar na nuvem.

**Tabela 14 - Critérios de referência e evidências disponíveis**
| Critério | Peso de referência | Evidência | Seção |
| :--- | :--- | :--- | :--- |
| Processo investigativo e registros | 3,0 | Histórico, fontes de curadoria, pesquisa criada e capturas; sem resultados representativos | 2, 7 e Anexo A |
| Integração curricular e domínio do conteúdo | 2,0 | Arquitetura, modelagem, validações e controles de acesso | 5 e 6 |
| Desenvolvimento e qualidade do trabalho | 2,0 | Interface publicada, build e registro de limitações | 6, 7 e 9 |
| Impacto social, ética e sustentabilidade | 1,5 | Prioridade por gratuidade, moderação e atenção à privacidade | 1.3, 5.4 e 9.2 |
| Apresentação e comunicação | 1,0 | Marca, telas, cartaz, QR e responsabilidade pela apresentação | 6.5 e Anexo A |
| Colaboração e autoavaliação | 0,5 | Atribuições informadas e declaração transparente de IA | 6.1 e Declarações |
*Fonte: critérios e pesos de referência do modelo Projeto_304; não foi fornecida ficha específica com pesos diferentes (SOUTO).*

Os pesos totalizam 10 pontos como referência do modelo, não como nota atribuída pela equipe. O Uai Bora materializa uma proposta local de descoberta cultural e oferece evidências de implementação. Seu amadurecimento depende de concluir as integrações pendentes e avaliar a experiência de pessoas reais. A entrega valoriza tanto o que foi construído quanto a apresentação transparente dos limites atuais.

## 11 HISTÓRICO DE REVISÕES

**Tabela 15 - Decisões e revisões documentadas**
| Etapa ou tarefa | Origem | O que foi apontado | O que mudou | Seção |
| :--- | :--- | :--- | :--- | :--- |
| Identidade e reconstrução | Solicitações de Ana Clara e registro de 16/11 | Necessidade de linguagem própria de BH | Cores vinho e terracota, fotografia e capivara oficial | 1 e 6.5 |
| Pesquisa da feira | Solicitação da equipe e registro de 17/11 | QR local não atende quem usa dados móveis | Adoção de Google Forms e QR com destino público | 4, 5 e 6 |
| Retorno após sugestão | Relato de Ana Clara e registro de 17/11 | Início parecia vazio após o envio | Retorno para Todos e limpeza dos filtros | 4 e 7 |
| Recuperação e publicação | Registros de 23/11 | Pasta não localizada e necessidade de repositório pessoal | Código recuperado, repositório pessoal criado e implantação na Vercel | 6.4 e 7 |
| Layout de celular | Relato de Ana Clara e commit b3e608f | Composição desproporcional em telas pequenas | Regras responsivas reunidas em mobile.css | 5 e 7 |
| Relatório e autoria | Informações da equipe em 25/11 | Necessidade de distinguir ideia, código, apoio e apresentação | Atribuições individualizadas, IA declarada e ausência de vídeo/fotos registrada | 6.1 e Declarações |
| Devolutiva específica do professor | Não fornecida | Não há devolutiva individual documentada para este relatório | Segue o modelo público Projeto_304, com limites explicitados | Documento completo |
*Fonte: histórico Git, solicitações registradas e informações confirmadas pela equipe (2026).*

<!-- quebra -->

## REFERÊNCIAS

BELO HORIZONTE. Portal Oficial de Belo Horizonte. Exposição Viva Mauricio - Mauricio de Sousa, a experiência imersiva. Disponível em: https://portalbelohorizonte.com.br/eventos/exposicao/artes-visuais/exposicao-viva-mauricio-mauricio-de-sousa-experiencia-imersiva. Acesso registrado na curadoria do projeto: 16 nov. 2026.

CENTRO CULTURAL BANCO DO BRASIL. Normas de visitação: CCBB Belo Horizonte. Disponível em: https://ccbb.com.br/belo-horizonte/normas-de-visitacao/. Acesso registrado na curadoria do projeto: 16 nov. 2026.

LIMA, Ana Clara dos Anjos et al. Uai Bora: código-fonte da plataforma. GitHub, 2026. Versão consultada: b3e608f. Disponível em: https://github.com/Anaclaradosanjos/uai-bora. Acesso em: 25 nov. 2026.

SOUTO, Mizael. Projeto_304: skill de relatório final de projeto de software. GitHub. Disponível em: https://github.com/mizaelsouto/Projeto_304. Acesso em: 25 nov. 2026.

UAI BORA. Plataforma de descoberta de eventos, cultura e lazer em Belo Horizonte. 2026. Disponível em: https://uai-bora.vercel.app/. Acesso em: 25 nov. 2026.

<!-- quebra -->

## DECLARAÇÕES

As participações abaixo reproduzem as informações fornecidas por Ana Clara dos Anjos Lima e confirmadas na preparação do relatório. O documento não contém assinaturas individuais nem as substitui.

Ana Clara dos Anjos Lima: autoria da ideia do Uai Bora e desenvolvimento do código em conjunto com João Pedro Miranda, com participação nas decisões de identidade e evolução do produto.

João Pedro Miranda: desenvolvimento do código do Uai Bora em conjunto com Ana Clara dos Anjos Lima.

Isaac Matos: contribuição com ideias e apoio à execução do projeto, sem atribuição de autoria do código principal.

Camily Anitta: contribuição com ideias e apoio à execução do projeto, sem atribuição de autoria do código principal.

Rebeca Arcanjo: responsabilidade pela apresentação do projeto na Feira Técnica, sem atribuição de desenvolvimento do código.

Gabriel Cavaleiro: responsabilidade pela apresentação do projeto na Feira Técnica, sem atribuição de desenvolvimento do código.

Jose Tadeu: responsabilidade pela apresentação do projeto na Feira Técnica, sem atribuição de desenvolvimento do código.

Foram utilizados Antigravity, do Google, e Codex/ChatGPT, da OpenAI, como ferramentas de apoio ao desenvolvimento, aos ajustes de interface, à organização técnica, às verificações e à documentação. A elaboração deste relatório também recebeu apoio de IA na inspeção do repositório, captura das telas, redação e diagramação. As informações acadêmicas, as contribuições dos integrantes e as decisões de escopo foram fornecidas ou confirmadas pela equipe por intermédio de Ana Clara. Não foi informado uso de outras ferramentas de IA. O texto final deve ser lido e revisado pelos integrantes antes da entrega.

Não há vídeo de apresentação e não serão incluídas fotografias dos integrantes, conforme decisão informada pela equipe. O anexo apresenta somente capturas da aplicação, preservando dados privados de usuários e respostas da pesquisa.

<!-- quebra -->

## ANEXO A - TELAS DA APLICAÇÃO

As oito capturas a seguir foram realizadas na aplicação publicada em 25 de novembro de 2026. O mapa usa a região pública da Pampulha, sem a localização pessoal de integrantes. Não foram capturados perfis privados, sessões administrativas, chaves ou respostas de visitantes. Figuras longas podem ser apresentadas em recortes legíveis da captura original. Sem fotos de integrantes e sem vídeo, por decisão da equipe.

**Figura A1 - Entrada e escolha entre conta e modo visitante**
![Tela ou diagrama do Uai Bora](anexos/telas/01-entrada.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026.*

<!-- quebra -->

**Figura A2 - Página inicial e caminhos de descoberta**
![Tela ou diagrama do Uai Bora](anexos/telas/02-inicio.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026.*

<!-- quebra -->

**Figura A3 - Eventos e informações do catálogo**
![Tela ou diagrama do Uai Bora](anexos/telas/03-eventos.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026.*

<!-- quebra -->

**Figura A4 - Lugares de Belo Horizonte**
![Tela ou diagrama do Uai Bora](anexos/telas/04-lugares.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026.*

<!-- quebra -->

**Figura A5 - Detalhes e funcionamento do CCBB Belo Horizonte**
![Tela ou diagrama do Uai Bora](anexos/telas/05-detalhes-lugar.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026.*

<!-- quebra -->

**Figura A6 - Busca de destino no mapa: Pampulha**
![Tela ou diagrama do Uai Bora](anexos/telas/06-mapa.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026. Mapa: Google Maps.*

<!-- quebra -->

**Figura A7 - Pesquisa pública da Feira Técnica**
![Tela ou diagrama do Uai Bora](anexos/telas/07-feira-tecnica.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026.*

<!-- quebra -->

**Figura A8 - Cartaz com QR code para a pesquisa**
![Tela ou diagrama do Uai Bora](anexos/telas/08-qr-publico.jpg)
*Fonte: captura da aplicação Uai Bora pela equipe, 25 de novembro de 2026.*

