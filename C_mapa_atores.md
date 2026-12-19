# C — Mapa de atores do atendimento ao Seguro-Desemprego

**Aluno:** Anderson Wesney de Almeida Souza.
**Serviço:** atendimento ao Seguro-Desemprego do trabalhador formal pelo CAIXA Cidadão/URA.
**Estado:** versão consolidada com as decisões D1–D7 e a recomendação R8 do assistente, solicitada pelo aluno na última rodada. A delegação de R8 está explicitada no transcript e é uma ressalva em relação à exigência de decisão pessoal do passo C.4 do tutorial. Este documento não constitui plano aprovado pela CAIXA ou pelo MTE.

## Escopo decidido

A jornada começa na busca de informação e termina com compreensão do próximo passo, encaminhamento identificado, desistência ou demanda aberta. O objetivo é identificar dependências que podem gerar recontatos por orientação insuficiente. A concessão do benefício é uma dependência externa à ligação, e encerramento da chamada não equivale ao recebimento do benefício. Essa fronteira foi decidida na **rodada 1, D1**, do [transcript](C_grill_transcript.md).

A **rodada 2, D2**, definiu oito atores no núcleo e os demais na camada de apoio. Núcleo significa prioridade de análise: não significa participação em todas as chamadas. Apoio não significa menor poder. Por exemplo, o CODEFAT tem influência estratégica, enquanto a Representação de trabalhadores integra o núcleo como participação proposta.

## Como as escolhas de 10/12 afetam as relações

As [perguntas e respostas complementares](C_grill_transcript.md#segunda-sessão-sobre-o-mesmo-atendimento-em-10122026) foram registradas ao desenhar o mesmo serviço no exercício 3.1. Elas esclarecem como interpretar as relações de D1, D3 e D6.

| Decisão de Anderson em 10/12 | Consequência para o mapa de atores |
|---|---|
| Rodadas 2 e 7. O trabalhador precisa localizar o atendimento. | A01 começa consultando a informação pública do canal. O material de acesso orienta a escolha do telefone, e A02 passa a interagir com o trabalhador na ligação. |
| Rodada 3. O autoatendimento pode resolver a dúvida. | O fluxo de A02 pode terminar ali. A03 orienta A01 apenas se houver conversa com um atendente. A passagem automática de A02 a A03 continua sem comprovação. |
| Rodada 4. A conversa é percebida pelo trabalhador e a consulta interna fica nos bastidores. | A03 é um único ator com duas atividades. A seta de orientação mostra o contato com A01. A consulta interna continua separada desse contato. |
| Rodada 5. A base consultada permanece desconhecida. | A03 pode consultar informações de apoio. Não há evidência para ligar essa consulta a A10 ou para atribuir a A13 a gestão de uma base específica. |
| Rodadas 1 e 6. A pessoa precisa saber como prosseguir. | Na escuta proposta, A04 pode pedir ao trabalhador que descreva a próxima ação e indique onde realizá-la. Registrar separadamente quem entendeu a ação e quem soube indicar o canal ajuda a localizar falhas de orientação. |

Exemplo para a revisão das mensagens. Se uma pessoa sabe que precisa apresentar recurso, mas desconhece o canal, a equipe registra a dificuldade de encaminhamento. O recontato pode complementar a análise mesmo quando ocorre dias depois. O exemplo ilustra o critério de avaliação e não descreve um caso observado.

## Diagrama de relações

Conforme **rodada 3, D3**, cada relação traz sua classificação:

- **[D] Documentada:** canal ou competência apoiado nas fontes da pesquisa, dentro do recorte indicado. Linha contínua não representa transferência garantida, integração técnica ou sequência obrigatória.
- **[I] Inferida:** relação funcional plausível, ainda sem confirmação da unidade, alçada ou execução local. Linha pontilhada e marcador [I].
- **[P] Proposta:** relação desejada para o diagnóstico ou melhoria; não observada como prática atual. Linha pontilhada e marcador [P].

```mermaid
flowchart LR
  subgraph N["Núcleo — prioridade de análise"]
    A01["Trabalhador requerente"]
    A02["URA CAIXA Cidadão"]
    A03["Atendente CAIXA Cidadão"]
    A04["Gestão do canal CAIXA"]
    A05["Ministério do Trabalho e Emprego"]
    A06["Rede SINE"]
    A07["Ouvidoria CAIXA"]
    A08["Representação de trabalhadores"]
  end
  subgraph S["Apoio — operação, tecnologia, acesso e governança"]
    A09["Supervisão do atendimento"]
    A10["Dataprev"]
    A11["SAC CAIXA"]
    A12["CODEFAT"]
    A13["Equipe técnica/fornecedor do canal"]
    A14["Encarregado de dados da CAIXA"]
    A15["TCU"]
    A16["Intérprete de Libras/ICOM"]
  end

  A01 -->|"[D] localiza o canal e liga para consultar o pagamento"| A02
  A02 -->|"[D] atendimento eletrônico; compreensão a verificar"| A01
  A03 -->|"[D] orientação humana quando disponível"| A01
  A01 -->|"[D] demanda do benefício ou recurso, conforme competência"| A05
  A01 -->|"[D] procura atendimento previsto no serviço de recurso"| A06
  A01 -->|"[D] manifesta demanda não solucionada"| A07
  A01 -->|"[D] informações e manifestações"| A11
  A01 -->|"[D] busca interpretação por videochamada"| A16
  A16 -->|"[D] interpreta atendimento do SAC"| A11
  A14 -->|"[D] interlocução sobre tratamento de dados"| A01
  A10 -->|"[D] processamento associado ao programa; arquitetura não descrita"| A05
  A12 -->|"[D] influência normativa e orçamentária no programa"| A05
  A15 -->|"[D] controle externo do programa"| A05
  A04 -.->|"[I] gestão do roteiro e da capacidade"| A02
  A09 -.->|"[I] apoio a exceções; alçada a validar"| A03
  A13 -.->|"[I] sustentação da plataforma"| A02
  A08 -.->|"[P] apresenta críticas e barreiras"| A04
  A04 -.->|"[P] presta devolutiva sobre sugestões"| A08
  A07 -.->|"[P] fornece síntese agregada de problemas"| A04
  A03 -.->|"[P] relata dificuldades para revisar mensagens"| A04
  A04 -.->|"[P] articula validação do conteúdo e encaminhamentos"| A05
  A01 -.->|"[P] relata compreensão e barreiras na escuta"| A04
  A04 -.->|"[P] devolve resultados da revisão"| A01
```

As setas [D] não significam que todos os serviços estejam disponíveis na mesma ligação. MTE e SINE tratam demandas conforme suas competências; SAC e Ouvidoria não concedem o benefício nem substituem recurso ao MTE. O atendimento por intérprete é alternativa de comunicação documentada, sem demonstração de transbordo da URA ou garantia de resolver toda demanda do Seguro-Desemprego.

Não foi desenhada uma conexão direta URA → Dataprev nem uma transferência automática URA → Atendente, porque faltam evidências. A existência de atendimento eletrônico e humano não comprova esse fluxo. Barreiras auditivas, de compreensão e de navegação são riscos da relação de orientação; não são novos atores nem falhas com frequência medida neste trabalho.

## Tabela de atores

Os nomes A01–A08 aparecem nominalmente na **rodada 2**; A09–A16, na **rodada 3**. As funções e limites são provenientes da [pesquisa v3](B_relatorio_assistente_v3.md), e não de declarações do aluno sobre o funcionamento interno do serviço.

| ID | Ator | Camada e categoria | Papel e limite | Entrada e saída da jornada | Base |
|---|---|---|---|---|---|
| A01 | Trabalhador requerente | Núcleo; usuário direto | Busca informação e avalia se compreendeu o próximo passo. | Entra com a necessidade; sai com orientação, encaminhamento, desistência ou demanda aberta. | F1, F5; D1 e D2. |
| A02 | URA CAIXA Cidadão | Núcleo; sistema de interface | Atendimento eletrônico; menus e transbordo não confirmados. Não se presume IA. | Atua durante a interação eletrônica; termina quando ela é encerrada ou interrompida. | F2; D2 e D3. |
| A03 | Atendente CAIXA Cidadão | Núcleo; operação humana | Orienta dentro de alçada e dados disponíveis, ainda a verificar. | Atua quando ocorre atendimento humano; encerra o contato, sem equivaler à resolução do benefício. | F2; D2. |
| A04 | Gestão do canal CAIXA | Núcleo; gestão operacional | Papel funcional inferido para roteiro, capacidade e qualidade; unidade competente pendente. | Atua transversalmente; não constitui etapa obrigatória do contato. | Inferência da v3; D2 e D3. |
| A05 | Ministério do Trabalho e Emprego | Núcleo; gestão do benefício | Concessão, valor e revisão administrativa; fronteira externa à ligação. | Integra a dependência institucional ou recebe demanda de sua competência. | F1, F6, F7; D1 e D2. |
| A06 | Rede SINE | Núcleo; atendimento presencial | Canal citado no serviço de recurso; competência e disponibilidade dependem da unidade. | Participa quando o trabalhador procura o atendimento aplicável; não se garante solução em toda unidade. | F6; D2. |
| A07 | Ouvidoria CAIXA | Núcleo; manifestações e mediação | Recebe demandas não solucionadas; análise agregada para este diagnóstico é proposta. | Entra quando acionada; tratamento da manifestação não equivale a concessão do benefício. | F2, F12; D2. |
| A08 | Representação de trabalhadores | Núcleo; voz crítica externa | Participação proposta; entidade e legitimidade representativa a definir. | Entraria na escuta e devolutiva, fora da operação de cada chamada. | Proposta da v3; D2 e D3. |
| A09 | Supervisão do atendimento | Apoio; suporte operacional | Papel funcional inferido para apoiar exceções; vínculo e alçada pendentes. | Atuaria quando necessário ao apoio da linha de frente. | Inferência da v3; D3. |
| A10 | Dataprev | Apoio; tecnologia e processamento | Participação documentada no programa; influência específica sobre a URA indeterminada. | Dependência de processamento, sem afirmar uma consulta durante cada ligação. | F8; D2 e D3. |
| A11 | SAC CAIXA | Apoio; informações e manifestações | Canal de informações e manifestações, distinto do recurso ao MTE. | Entra quando acionado; sai ao concluir ou encaminhar a demanda conforme sua competência. | F2; D3. |
| A12 | CODEFAT | Apoio; governança normativa e orçamentária | Influência estratégica; não aprova individualmente chamadas ou alterações do roteiro. | Atua sobre o programa de modo transversal. | F7; D3. |
| A13 | Equipe técnica/fornecedor do canal | Apoio; sustentação da plataforma | Categoria funcional inferida; empresa, contrato e responsabilidades locais não identificados. | Atuaria em manutenção, incidentes e mudanças; não é etapa da chamada. | Inferência da v3; D3. |
| A14 | Encarregado de dados da CAIXA | Apoio; proteção de dados | Interlocução sobre tratamento de dados; fluxo específico de gravações pendente. | Entra em demandas de sua competência; atuação transversal. | F9; D3. |
| A15 | TCU | Apoio; controle externo | Fiscaliza o programa; não orienta o cidadão em cada ligação. | Atua em fiscalizações e acompanhamento de resultados. | F8, F10; D3. |
| A16 | Intérprete de Libras/ICOM | Apoio; intermediário de acessibilidade | Interpreta atendimento da CAIXA na alternativa documentada; conexão direta com URA não demonstrada. | Entra na videochamada de interpretação e sai quando ela termina. | F11; D3. |

## Prioridade de escuta e inclusão — D4

A **rodada 4, D4**, definiu a prioridade de ouvir diretamente trabalhadores que recontataram ou desistiram, pessoas com barreiras auditivas ou de compreensão e pessoas com experiências bem resolvidas para comparação. Esses perfis são recortes do ator Trabalhador requerente, e não novas organizações ou personas apresentadas como entrevistados reais.

A Representação de trabalhadores apoiará a escuta proposta sem substituir os relatos diretos. A seleção não ficará restrita a quem conseguiu registrar uma reclamação na Ouvidoria. A participação de quem desistiu ou teve dificuldade de acesso permite investigar experiências ausentes dos registros formais, enquanto os casos bem resolvidos ajudam a comparar condições e necessidades.

A escuta com beneficiários ainda não foi executada. Esta decisão orienta o desenho da pesquisa; não autoriza afirmar resultados, frequências ou causas já confirmadas. A coordenação e a devolutiva propostas foram definidas na rodada de governança, D7.

## Primeira prioridade de melhoria — D5

A **rodada 5, D5**, priorizou a clareza das mensagens e dos encaminhamentos. A ação proposta é revisar a orientação com Atendente CAIXA Cidadão, Gestão do canal CAIXA e Ministério do Trabalho e Emprego, respeitando a distinção entre operação do canal e competência sobre o benefício. A revisão deve permitir ao trabalhador entender o que foi possível informar, o que permanece pendente e qual é o próximo passo ou destinatário.

A compreensão da orientação revisada será avaliada com os perfis selecionados em D4. Casos bloqueados por informação incorreta, desatualizada ou indisponível serão registrados para investigação técnica, sem presumir que uma mudança de linguagem resolverá o problema. A definição da integração existente e das alçadas continua como pendência de evidência.

Essas relações de colaboração são propostas para a melhoria: Atendente CAIXA Cidadão → Gestão do canal CAIXA, trazendo dificuldades da orientação; Gestão do canal CAIXA ↔ Ministério do Trabalho e Emprego, articulando conteúdo e encaminhamentos conforme competência; Trabalhador requerente → responsáveis pela revisão, relatando compreensão e barreiras. Não são fluxos atuais comprovados nem compromissos aceitos pelas instituições. O critério principal de sucesso foi definido em D6; a governança proposta, em D7.

## Critério de sucesso — D6

A **rodada 6, D6**, estabeleceu como critério principal a compreensão do próximo passo e do canal responsável. Na avaliação proposta, o trabalhador deverá conseguir explicar o que pode fazer após a orientação e a quem dirigir a demanda quando houver encaminhamento. Esse critério será observado nos diferentes perfis escolhidos em D4, registrando também dificuldades de acesso e compreensão.

Os recontatos pelo mesmo motivo serão um indicador complementar. A análise deve distinguir repetição causada por orientação insuficiente de nova consulta motivada por mudança de situação ou de parcela. O indicador não será interpretado isoladamente como prova de resolução do benefício, conforme os limites da pesquisa B.

Não há resultados medidos nem meta numérica definida. Primeiro será necessário estabelecer a situação inicial e um procedimento de observação consistente. A duração da chamada pode contextualizar o atendimento, mas não foi escolhida como critério principal de sucesso.

## Coordenação e atualização — D7

A **rodada 7, D7**, definiu Anderson Wesney de Almeida Souza como responsável pela versão acadêmica. Para eventual aplicação institucional, a Gestão do canal CAIXA é a coordenadora proposta, com apoio da Ouvidoria CAIXA e do Ministério do Trabalho e Emprego na validação, conforme as competências de cada ator.

A revisão proposta é mensal e também sempre que novas evidências alterarem atores, relações ou pendências. Cada revisão deve preservar a rastreabilidade entre fonte, classificação da relação e mudança no mapa. A devolutiva aos trabalhadores e à Representação de trabalhadores integra a proposta, permitindo mostrar como os relatos influenciaram a análise.

A denominação Gestão do canal CAIXA continua sendo um papel funcional: a unidade competente e suas alçadas não foram identificadas documentalmente. A coordenação proposta não atribui autoridade já comprovada, não cria obrigações para instituições e não significa que reuniões, entrevistas ou revisões mensais estejam agendadas. A aplicação institucional depende de confirmação de competência, disponibilidade e adesão.

## Regra de evidência e pendências — R8

A regra abaixo é a **recomendação R8 do assistente**, solicitada pelo aluno na rodada 8. Sua autoria está separada das decisões D1–D7: uma relação poderá ser reclassificada como documentada após documento oficial ou observação autorizada registrada, com fonte, data e escopo compatíveis com a afirmação. O registro deve indicar o que a evidência comprova, os seus limites e a alteração feita no mapa. Uma opinião ou a própria entrevista acadêmica não basta para comprovar o funcionamento interno do canal.

Uma observação de atendimento sustenta apenas o recorte efetivamente observado; não comprova, por si só, arquitetura de sistemas ou competência formal. Para afirmar fornecedor, contrato ou alçada normativa, é necessário documento pertinente à responsabilidade alegada. Essa aplicação mantém o limite de evidência da pesquisa v3.

Pendências de evidência, identificadas em B: alçada e telas do atendente; vínculo e supervisão; responsável formal pelo roteiro; fornecedor e contrato; arquitetura de dados; frequência atual das queixas específicas da URA; alcance da alternativa acessível. Respostas do aluno sobre o desenho do mapa não encerram essas lacunas factuais. A v3 define critérios para investigá-las.

A pendência pedagógica é a adoção pessoal da regra R8: o aluno pediu que o assistente respondesse, em vez de escolher uma opção. A entrega preserva esse fato. As demais lacunas são de pesquisa sobre o serviço, não itens que possam ser encerrados por uma declaração do aluno ou do assistente.

| Pendência | Evidência para reavaliar | Encaminhamento proposto |
|---|---|---|
| Integração URA–Dataprev | Documento de arquitetura vigente ou confirmação técnica específica, com componente e período identificados. | Coordenação proposta articula com áreas competentes; não desenhar conexão direta como fato enquanto faltar prova. |
| Alçada do atendente e responsável pelo roteiro | Documento de atribuições e, quando cabível, demonstração autorizada das informações disponíveis. | Separar execução, supervisão, aprovação do roteiro e conteúdo do benefício. |
| Fornecedor e responsabilidades técnicas | Contrato ou documento oficial aplicável à operação analisada. | Manter a categoria funcional sem nomear empresa não identificada. |
| Queixas, compreensão e recontatos | Registros agregados ou pesquisa com período, categorias e método definidos. | Aplicar os perfis D4 e os critérios D6 sem extrapolar um ranking ou taxa de falha ainda não medidos. |
| Alcance da alternativa acessível | Documento do serviço e avaliação autorizada da jornada específica. | Diferenciar oferta geral de interpretação e efetiva continuidade da demanda do benefício. |

## Fontes e decisões

As fontes F1–F10 estão identificadas com links na [pesquisa v1](B_relatorio_assistente_v1.md#fontes-consultadas); F11–F12 e os limites de consulta estão na [pesquisa v3](B_relatorio_assistente_v3.md#8-fontes-e-evolução-rastreável). O diagrama representa canais e competências conforme essa pesquisa, com as hipóteses e propostas explicitamente separadas.

Rastreabilidade: **D1** delimita serviço, objetivo e fronteira; **D2** define o núcleo e o apoio; **D3** determina a legenda e a preservação das incertezas; **D4** escolhe os perfis prioritários de escuta e o apoio da representação; **D5** prioriza a clareza das mensagens e dos encaminhamentos; **D6** estabelece compreensão como critério principal e recontatos como complemento; **D7** define coordenação proposta, apoio, revisão e devolutiva. **R8** é a recomendação do assistente para evidência de fechamento, solicitada pelo aluno e identificada separadamente. Todas as interações constam no [transcript integral](C_grill_transcript.md).
