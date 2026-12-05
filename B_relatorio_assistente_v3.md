# B — Pesquisa final para a entrevista, versão 3

**Assistente 1:** OpenAI/Codex. **Aluno:** Anderson Wesney de Almeida Souza.

**Data:** 05/12/2026. Esta versão responde à [segunda auditoria integral de Gemini](B_relatorio_auditoria_v2.md), preservando as versões anteriores. É a pesquisa final da parte B, ainda sujeita às escolhas do aluno na parte C. Não é relatório de operação interna nem comprovação de pesquisa com beneficiários.

## 1. Registro completo de decisões após a auditoria 2

| Gatilho da auditoria 2 | Tratamento e delta sobre a v2 | Onde verificar |
|---|---|---|
| A2-01 — poder da Dataprev versus integração desconhecida | Corrigir a ambiguidade: separar influência no processamento do programa de poder sobre a chamada. Examinar cenários técnicos condicionais sem classificá-los como arquitetura existente. Defender que lote não significa necessariamente baixo poder. | Seções 3 e 6. |
| A2-02 — inclusão pouco operacionalizada | Acrescentar a barreira à relação de orientação, buscar evidência de alternativa acessível e definir verificação por perfil. Não presumir que reclamações genéricas comprovem falha específica da URA. | Seções 4, 5 e 7. |
| A2-03 — CODEFAT isolado da eficiência operacional | Explicitar sua influência normativa e orçamentária com base legal. Defender o limite: não atribuir controle direto do roteiro ou condicionamento específico de repasse sem norma ou instrumento correspondente. | Seções 3 e 6. |
| Prioridade final 1 — validar o que o atendente enxerga | Manter a questão factual aberta, com plano de apuração. Corrigir a sugestão de perguntar ao aluno como se ele pudesse confirmar telas internas: a entrevista decide como tratar a incerteza, não fabrica a informação. | Seção 7, P1. |
| Prioridade final 2 — listar três principais queixas existentes | Fazer consulta documental adicional e extrair três temas qualitativos do caso do curso. Manter pendente um ranking atual específico da URA: não há base validada para denominá-los as três queixas mais frequentes. | Seção 4 e pendência P2. |
| Prioridade final 3 — identificar quem pode mudar o roteiro | Separar a autoridade sobre informação do benefício da responsabilidade pelo canal. Transformar a alçada desconhecida em marco de validação com evidência exigida. | Seções 6 e 7, P3. |
| Limitações reiteradas — arquitetura, IA e vínculo empregatício | Preservar as pendências legítimas da v2; nenhuma alteração cria fornecedor, integração, IA ou terceirização fictícios. | Seções 3, 5 e 7. |

As correções já reconhecidas na auditoria 2 — propósito, incentivos e diferenciação entre atendimento e supervisão — são mantidas. A [v2](B_relatorio_assistente_v2.md) contém o tratamento individual de A1-01, A1-02, A1-03 e das prioridades adicionais da primeira auditoria. Não houve uma terceira auditoria por outro modelo.

## 2. Escopo e propósito mantidos da v2

O serviço é o atendimento ao Seguro-Desemprego do trabalhador formal pelo canal telefônico CAIXA Cidadão, com atenção à URA e à orientação sobre pagamento. A FAQ identifica o telefone 0800 726 0207 como canal de consulta [F1]; a CAIXA distingue atendimento eletrônico e humano [F2]. A jornada começa na necessidade de informação e termina com orientação compreendida, encaminhamento identificado, desistência ou demanda aberta. Encerrar a chamada não equivale a pagar o benefício.

O propósito é identificar dependências que dificultam compreender o próximo passo e provocam contatos repetidos por orientação insuficiente. Recontatos por nova parcela ou mudança real de situação não serão automaticamente classificados como falha. Mantêm-se, como propostas, indicadores de compreensão, encaminhamento com destinatário e recontato classificado por motivo. Não há linha de base, meta quantitativa ou prazo institucional pactuado.

## 3. Poderes e dependências corrigidos — A2-01 e A2-03

A CAIXA atua como agente pagador; o MTE responde pelas matérias de concessão, valor e revisão administrativa [F1, F5, F6]. A Dataprev participa do processamento do programa [F8]. Isso sustenta poder técnico sobre componentes sob sua responsabilidade, mas **não determina seu poder sobre a URA**, que permanece indeterminado enquanto não se conhece a dependência concreta.

Em resposta a A2-01, distinguem-se três cenários analíticos, sem afirmar que algum foi observado:

| Cenário a investigar | Efeito possível sobre a orientação | Evidência que distinguiria o cenário |
|---|---|---|
| Consulta direta ou mediada a um serviço de dados durante o atendimento | Indisponibilidade, permissão ou qualidade da resposta podem impedir a orientação. | Arquitetura vigente, sistema consultado e tratamento documentado de falhas. |
| Consulta a dados previamente atualizados por lote ou réplica | Atualização atrasada, incompleta ou incorreta pode manter o cidadão sem resposta útil. | Origem dos campos, periodicidade real, conciliação e data de referência visível. |
| Informação obtida em sistemas ou processos da própria CAIXA, sem dependência direta identificada para aquela dúvida | O limite pode estar no roteiro, na alçada, na apresentação ou em outra dependência ainda desconhecida. | Caso concreto e rastreio autorizado de quem produz cada informação. |

A sugestão do auditor de reduzir o poder no cenário de lote não é adotada automaticamente: um dado indispensável pode bloquear a orientação mesmo sem consulta em tempo real. O meio de integração, sozinho, não mede poder. Também não se afirma que consultar uma API prove integração direta entre URA e Dataprev.

Em resposta a A2-03, a leitura do art. 19 da Lei 7.998 confirma competências do CODEFAT sobre planos, orçamentos, acompanhamento e fiscalização do FAT [F7]. Isso justifica influência estratégica na discussão de eficiência do programa. Entretanto, a lei consultada não comprova um mecanismo específico que condicione repasses à alteração do roteiro da URA. O mapa não o chamará de aprovador operacional do canal nem de proprietário exclusivo do orçamento. Acompanhamento de resultados e articulação de melhorias são relações analíticas propostas dentro das competências, não pactos já firmados.

## 4. Inclusão e vozes críticas com evidência — A2-02 e prioridade final 2

A relação **URA → Trabalhador requerente**, quando transmite orientação por voz, deve trazer a anotação de risco: barreiras auditivas, de compreensão e de navegação podem impedir que a mensagem resulte em próximo passo entendido. Essa anotação é um risco a testar, não um ator e nem uma taxa de falha medida. As situações não são equivalentes: linguagem simples pode ajudar a compreensão, mas não elimina uma barreira sensorial.

A página oficial de atendimento em Libras informa uma alternativa com intérpretes do ICOM por videochamada, incluindo atendimento do SAC CAIXA e pontos físicos [F11]. Essa evidência acrescenta **Intérprete de Libras/ICOM** ao inventário de possíveis intermediários de acesso. Não demonstra transbordo automático da URA nem garante resolução de toda demanda do Seguro-Desemprego nesse canal. A necessidade de equipamento e conexão para videochamada deve ser considerada na avaliação da alternativa.

A consulta adicional à página de governança da CAIXA identifica relatórios de Ouvidoria e descreve sua função de incorporar expectativas de usuários [F12]. Não foi obtida nesta rodada uma base classificada que permitisse calcular a frequência atual de queixas sobre orientação incompreensível especificamente na URA. Assim, a exigência de listar as três principais queixas por frequência continua aberta.

Há, entretanto, material documental já disponível para orientar a investigação: o caso acadêmico fornecido pelo curso descreve **respostas inconclusivas**, **inconsistências entre canais** e **encaminhamentos repetidos entre instituições** [F4, pp. 11–14]. Esses são três temas qualitativos do estudo, sem ranking, extrapolação estatística ou validação independente dos registros internos que ele menciona. As personas do estudo também não são entrevistados deste trabalho. A notícia oficial do TCU aponta dificuldades de orientação e integração no serviço digital do MTE [F10]; isso reforça o interesse de investigar a fronteira institucional, sem medir a URA.

A proposta de escuta combina usuários que obtiveram resposta, recontataram e desistiram. A **Representação de trabalhadores** continua como participação proposta, com entidade e legitimidade a definir. Sua presença não substitui relatos diretos nem significa que todas as pessoas desempregadas estejam representadas. Não serão copiadas manifestações identificáveis para um repositório público.

## 5. Inventário para as escolhas da parte C

Este quadro conserva o inventário da v2 e acrescenta o intermediário de acessibilidade motivado por A2-02. O aluno selecionará os atores do mapa e explicitará os que permanecerem fora do núcleo. “Confirmado” se refere à função geral documentada, não a todas as relações possíveis.

| Ator | Categoria | Papel e condição de evidência |
|---|---|---|
| Trabalhador requerente | Usuário direto | Procura orientação; público confirmado [F5]. Perfis de barreira e recontato são recortes da pesquisa. |
| URA CAIXA Cidadão | Sistema de interface | Atendimento eletrônico confirmado [F2]; menus, autenticação e transferência pendentes. |
| Atendente CAIXA Cidadão | Operação humana | Atendimento humano confirmado [F2]; telas, vínculo e alçada pendentes. |
| Supervisão do atendimento | Apoio operacional | Papel funcional inferido, separado da execução; unidade e poderes a validar. |
| Gestão do canal CAIXA | Gestão operacional | Papel funcional inferido; responsável formal pelo roteiro e pela qualidade a identificar. |
| Ministério do Trabalho e Emprego | Gestão do benefício | Concessão, valor e revisão, conforme canais e competências [F1, F6, F7]. |
| Dataprev | Processamento e tecnologia | Participação no programa documentada [F8]; influência específica sobre a URA indeterminada. |
| Rede SINE | Atendimento e apoio presencial | Canal citado no serviço de recurso [F6], sujeito à competência e disponibilidade local. |
| SAC CAIXA | Manifestações e informações | Canal documentado [F2]; não substitui recurso administrativo ao MTE. |
| Ouvidoria CAIXA | Mediação e manifestações não solucionadas | Papel documentado [F2, F12]; análise de causas para este projeto é proposta. |
| CODEFAT | Governança normativa e orçamentária | Competências estratégicas confirmadas [F7]; fora da operação individual, com influência sobre o programa. |
| Equipe técnica/fornecedor do canal | Sustentação da plataforma | Categoria funcional inferida; empresa e contrato não identificados. |
| Encarregado de dados da CAIXA | Proteção de dados | Interlocução institucional documentada [F9]; fluxo específico de gravações pendente. |
| TCU | Controle externo | Fiscalização do programa documentada [F8, F10]; não orienta cada ligação. |
| Representação de trabalhadores | Voz crítica externa | Participação proposta; não equivale a um conselho já atuante neste projeto. |
| Intérprete de Libras/ICOM | Intermediário de acessibilidade | Alternativa de interpretação para atendimento da CAIXA documentada [F11]; conexão direta com a URA não demonstrada. |

## 6. Relações, prioridades de escuta e governança

Mantêm-se da v2 as relações de ligação do trabalhador com a URA, orientação humana quando disponível, manifestação ao SAC/Ouvidoria e serviços de competência do MTE/SINE. Não compõem uma trilha obrigatória. Relações propostas de devolutiva entre gestão e representação de trabalhadores precisam de legenda própria. A ligação URA → atendente continua a verificar.

**Delta A2-02:** explicitar a barreira na seta de orientação e representar, se escolhido pelo aluno, trabalhador ↔ Intérprete de Libras/ICOM ↔ SAC CAIXA como alternativa documental de comunicação [F11]. Isso não é uma promessa de continuidade automática da ligação nem de concessão pelo SAC.

**Delta A2-03:** explicitar CODEFAT → governança do programa como influência normativa e orçamentária [F7]. A apresentação de sínteses de problemas ao espaço de governança é proposta, a validar quanto ao instrumento e à competência; não se cria uma aprovação do conselho para cada correção de mensagem.

**Delta A2-01:** Dataprev permanece na camada de dependências do programa, sem seta factual direta para a URA. A prioridade de sua participação numa mudança do canal depende de esclarecer o componente técnico afetado.

A matriz da v2 permanece uma hipótese para orientar escuta. Trabalhador tem baixo poder individual e alto interesse; atendente, poder operacional limitado; gestão do canal, poder presumido sobre roteiro e capacidade, sujeito à confirmação; MTE, poder sobre o benefício; Ouvidoria, influência sobre manifestações e causas. Incentivos e resistências continuam hipóteses: menos retrabalho pode beneficiar operadores, enquanto treinamento e revisão de metas podem gerar custos. Não se confirmou meta baseada exclusivamente na duração da chamada.

Em resposta a A2-03, acrescenta-se CODEFAT com **alto poder estratégico documentado** e **interesse operacional cotidiano não medido**. Não se aceita “baixo interesse” como fato sem escuta. Em resposta a A2-01, o poder da Dataprev sobre o canal passa a **indeterminado**, preservando sua influência sobre os sistemas do programa. Essas classificações evitam equiparar autoridade normativa, capacidade técnica e comando operacional.

## 7. Pendências transformadas em marcos verificáveis

Prazos abaixo são propostas relativas ao início de uma futura pesquisa aplicada; não são compromissos da CAIXA ou do MTE. O aluno decidirá a governança acadêmica na entrevista. Sem acesso institucional, a pendência permanece declarada.

| ID e gatilho | Entrega de validação | Responsável proposto e marco | Critério de fechamento |
|---|---|---|---|
| P1 — A2-01 e prioridade 1 | Identificar informação visível ao atendente e sua origem. | Pesquisador solicita esclarecimento à gestão e área técnica competente; primeira rodada de apuração. | Documento ou demonstração autorizada e anonimizada, com data e escopo; opinião do aluno não encerra o item. |
| P2 — A2-02 e prioridade 2 | Verificar queixas sobre orientação e barreiras de acesso. | Pesquisador com Ouvidoria, se houver colaboração; antes de estabelecer metas. | Base agregada com período, canal, definição das categorias e denominador, ou registro explícito de indisponibilidade. Três temas do caso não são ranking atual. |
| P3 — prioridade 3 | Identificar quem aprova roteiro, conteúdo do benefício e alteração técnica. | Pesquisador solicita confirmação às áreas CAIXA/MTE; antes de atribuir responsabilidades de implementação. | Unidade, alçada e instrumento documentados; separar conteúdo institucional de operação do canal. |
| P4 — A2-02 | Avaliar uma jornada com barreira auditiva e outra de compreensão. | Pesquisa com participação consentida dos perfis envolvidos; antes de recomendar alternativa como suficiente. | Verificar acesso, compreensão e continuidade; registrar também quem não conseguiu acessar. |
| P5 — A2-03 | Verificar instrumento de acompanhamento orçamentário aplicável à melhoria. | Pesquisa documental junto à governança competente; antes de propor condicionamento de recursos. | Instrumento específico identificado. Na ausência dele, conservar apenas a influência estratégica comprovada. |
| P6 — limitações reiteradas | Confirmar contrato, alçadas, eventual integração e responsabilidades técnicas. | Gestão e áreas técnicas, se acessíveis; antes de recomendar mudança de arquitetura. | Evidência do canal e período analisados; não presumir fornecedor, terceirização ou uso de IA. |

O mapa terá responsável por atualização a designar na parte C, registro de fontes e revisão quando uma hipótese mudar. Esta é uma proposta acadêmica coerente com a aula 2 [F3], não um plano institucional aprovado. A entrevista deve decidir o desenho do artefato e os critérios de validação; ela não substituirá pesquisa operacional.

## 8. Fontes e evolução rastreável

**F1–F10:** mesmas fontes com título e URLs integrais em [B_relatorio_assistente_v1.md](B_relatorio_assistente_v1.md#fontes-consultadas). F4 foi relido nas pp. 11–14 para responder à prioridade 2; F7 foi reconferido no art. 19 para responder a A2-03. Consulta: 05/12/2026.

**F11 — CAIXA, Atendimento em Libras por videochamada:** [página oficial](https://www.caixa.gov.br/atendimento/libras/Paginas/default.aspx). Conteúdo disponível no resultado indexado da busca; a abertura direta pela ferramenta apresentou erro. Usado para descrever a oferta geral, sem teste do serviço. Acrescentado por A2-02.

**F12 — CAIXA, Governança Corporativa, seção Ouvidoria:** [página oficial](https://www.caixa.gov.br/sobre-a-caixa/governanca-corporativa/paginas/default.aspx). Consulta documental identifica a função da Ouvidoria e o acesso a relatórios; não fornece nesta pesquisa um ranking específico da URA. Acrescentado por A2-02 e prioridade final 2.

**Cadeia:** pesquisa v1 → auditoria Gemini v1 → pesquisa v2 → auditoria Gemini v2 → pesquisa v3. As auditorias foram executadas sobre o corpus, sem navegação independente; as verificações web adicionais desta v3 são do assistente 1. Cada mudança substantiva está ligada ao achado ou prioridade que a motivou na seção 1.
