# C — Mapa de atores do atendimento ao Seguro-Desemprego

**Aluno:** Anderson Wesney de Almeida Souza.
**Serviço:** atendimento ao Seguro-Desemprego do trabalhador formal pelo CAIXA Cidadão/URA.
**Estado:** versão provisória, construída após três rodadas respondidas. As rodadas 4–8 e a consolidação final estão pendentes. Este documento não constitui plano aprovado pela CAIXA ou pelo MTE.

## Escopo decidido

A jornada começa na busca de informação e termina com compreensão do próximo passo, encaminhamento identificado, desistência ou demanda aberta. O objetivo é identificar dependências que podem gerar recontatos por orientação insuficiente. A concessão do benefício é uma dependência externa à ligação, e encerramento da chamada não equivale ao recebimento do benefício. Essa fronteira foi decidida na **rodada 1, D1**, do [transcript](C_grill_transcript.md).

A **rodada 2, D2**, definiu oito atores no núcleo e os demais na camada de apoio. Núcleo significa prioridade de análise: não significa participação em todas as chamadas. Apoio não significa menor poder. Por exemplo, o CODEFAT tem influência estratégica, enquanto a Representação de trabalhadores integra o núcleo como participação proposta.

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

  A01 -->|"[D] liga para consultar o pagamento"| A02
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

## Pendências de evidência e de decisão

Pendências de evidência, identificadas em B: alçada e telas do atendente; vínculo e supervisão; responsável formal pelo roteiro; fornecedor e contrato; arquitetura de dados; frequência atual das queixas específicas da URA; alcance da alternativa acessível. Respostas do aluno sobre o desenho do mapa não encerram essas lacunas factuais. A v3 define critérios para investigá-las.

Pendências da entrevista: prioridade de escuta, prioridade de melhoria, critério de sucesso, manutenção do mapa e consolidação final. Esses pontos serão preenchidos somente após as respostas correspondentes, sem atribuir escolhas não feitas ao aluno.

## Fontes e decisões

As fontes F1–F10 estão identificadas com links na [pesquisa v1](B_relatorio_assistente_v1.md#fontes-consultadas); F11–F12 e os limites de consulta estão na [pesquisa v3](B_relatorio_assistente_v3.md#8-fontes-e-evolução-rastreável). O diagrama representa canais e competências conforme essa pesquisa, com as hipóteses e propostas explicitamente separadas.

Rastreabilidade atual: **D1** delimita serviço, objetivo e fronteira; **D2** define o núcleo e o apoio; **D3** determina a legenda e a preservação das incertezas. As três decisões podem ser conferidas no [transcript integral em andamento](C_grill_transcript.md).
