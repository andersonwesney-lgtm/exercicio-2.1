# B — Pesquisa inicial, versão 1

**Autor da pesquisa:** OpenAI/Codex, nesta conversa.  
**Aluno:** Anderson Wesney de Almeida Souza.  
**Consulta documental:** 5 de dezembro de 2026.  
**Método:** pesquisa web em fontes oficiais, leitura da aula 2 e do estudo de caso do curso. Não houve ligação experimental, entrevista com servidores ou acesso a sistemas internos. Esta é a primeira versão, preservada para auditoria por outro modelo.

## 1. Serviço e pergunta de diagnóstico

O serviço escolhido é o atendimento ao Seguro-Desemprego do trabalhador formal pelo canal telefônico CAIXA Cidadão, da Caixa Econômica Federal, com atenção à URA e à orientação sobre o pagamento. O número 0800 726 0207 aparece na FAQ oficial como um dos meios de acompanhamento da parcela [F1]. A página geral de atendimento distingue atendimento eletrônico e humano, com disponibilidades diferentes [F2]. Essas publicações demonstram a existência dos canais, mas não revelam a árvore completa de menus nem garantem que qualquer demanda possa ser resolvida por telefone.

A pergunta que orienta o diagnóstico é: quais dependências institucionais dificultam que o trabalhador saia do contato sabendo a situação do pagamento e seu próximo passo? A fronteira operacional começa na necessidade de informação, passa pela ligação e termina na orientação compreendida, encaminhamento identificado, interrupção ou desistência. A obtenção do benefício é um resultado mais amplo; uma chamada encerrada não comprova que houve pagamento.

## 2. Método e limites da evidência

A aula 2 propõe definir o propósito, identificar atores além da linha de frente, examinar poder e interesse, investigar incentivos e tornar relações visíveis [F3, páginas 30–49]. Adoto essa sequência como método analítico. O trabalho de referência sobre a URA descreve problemas de fragmentação e distingue operação de atendimento de decisões sobre o benefício [F4, páginas 5–7]. Trata-se de um estudo acadêmico situado, não de um manual vigente da CAIXA. Seus diagnósticos não são tratados aqui como observação própria nem como prova de que toda ligação atual percorre o mesmo fluxo.

Classificação usada: **confirmado** indica apoio direto em documento público; **inferido** representa um papel funcional necessário à análise, ainda sem descrição local verificável; **proposto** designa critério ou ação desejável, sem afirmar que já existe. Não foi encontrada, nesta primeira rodada, documentação pública suficiente para identificar fornecedor da URA, critérios internos de escalonamento, compartilhamento de protocolos ou tecnologia de reconhecimento de fala. Atendimento automatizado não é evidência, por si só, de inteligência artificial.

## 3. Base institucional

A CAIXA se apresenta como agente pagador; o MTE calcula o benefício segundo as regras do programa [F5]. A FAQ da CAIXA direciona questões de concessão e valor aos canais do MTE [F1]. O serviço oficial de recurso administrativo identifica o MTE como destinatário da revisão e disponibiliza caminhos digitais e presenciais [F6]. Portanto, informar sobre pagamento, decidir direito ao benefício e revisar indeferimento são funções distintas.

A Lei 7.998 atribui competências deliberativas ao CODEFAT e tarefas técnico-administrativas ao Ministério do Trabalho [F7, artigos 19 e 20]. Não há base para representar o conselho como aprovador individual de uma chamada. A participação da Dataprev no processamento de dados e os riscos da relação contratual são documentados em fiscalização do TCU [F8]. Essa evidência sustenta sua presença no contexto tecnológico, sem demonstrar uma conexão direta e síncrona entre cada chamada da URA e seus sistemas.

## 4. Inventário inicial de atores

| Ator | Categoria | Papel e interesse na jornada | Base e limite |
|---|---|---|---|
| Trabalhador requerente | Usuário direto | Busca informação útil, previsibilidade e acesso ao pagamento; decide persistir, mudar de canal ou reclamar. | Público do serviço [F5]; interesses são interpretação analítica. |
| URA CAIXA Cidadão | Sistema de interface | Apresenta atendimento eletrônico e conduz a interação inicial. | Existência confirmada [F2]; menus e validações internos não confirmados. |
| Atendente CAIXA Cidadão | Operação humana | Orienta dentro das informações e competências disponíveis. | Atendimento humano confirmado [F2]; alçadas e telas de trabalho permanecem desconhecidas. |
| Gestão do canal CAIXA | Gestão operacional | Pode influenciar roteiro, capacidade e qualidade do atendimento. | Papel funcional inferido; unidade responsável e alçada não identificadas. |
| Ministério do Trabalho e Emprego | Gestor público do benefício | Atua sobre concessão, valor e revisão administrativa; interessa-se pela regularidade do programa. | Competência institucional e canais confirmados [F1, F6, F7]. |
| Dataprev | Sustentação tecnológica | Processa dados relevantes ao benefício e implementa operações dos sistemas sob contratação. | Evidência de auditoria [F8]; contrato e integração atuais da URA precisam de verificação específica. |
| Rede SINE | Atendimento presencial e apoio | Constitui alternativa para tratar demandas do benefício conforme o serviço e a unidade. | Canal citado no serviço de recurso [F6]; disponibilidade local não é uniforme. |
| CODEFAT | Governança normativa | Delibera sobre o programa e recursos; condiciona a atuação dos executores. | Competências legais [F7]; fora da operação individual da ligação. |
| SAC CAIXA | Atendimento de manifestações | Recebe reclamações e outras manifestações sobre serviços da CAIXA. | Canal institucional confirmado [F2]; não equivale a recurso contra indeferimento do MTE. |
| Ouvidoria CAIXA | Tratamento de manifestações não solucionadas | Recebe insatisfação persistente com atendimento e permite visibilidade de falhas. | Finalidade geral confirmada [F2]; não decide concessão do benefício. |
| Equipe técnica/fornecedor do canal | Suporte à operação | Sustenta disponibilidade, alterações e incidentes da plataforma. | Papel inferido; não foi identificado fornecedor específico. |
| Encarregado de dados da CAIXA | Proteção de dados e interlocução | Canal para demandas sobre tratamento de dados; interessa-se por transparência e direitos dos titulares. | Papel institucional descrito no aviso de privacidade [F9]; fluxo específico da gravação telefônica não verificado. |
| TCU | Controle externo | Avalia governança e resultados, com capacidade de influenciar correções estruturais. | Fiscalização do seguro-desemprego documentada [F8, F10]; não participa de toda chamada. |

## 5. Relações, entradas e saídas

Na interface, **trabalhador → URA** representa o início da ligação e a interação eletrônica; **atendente → trabalhador** representa orientação humana quando esse atendimento ocorre. A relação **URA → atendente** é uma possibilidade de desenho a verificar, e não uma transferência garantida pela simples existência dos dois modos.

No contexto institucional, **MTE → CAIXA** expressa a dependência entre gestão do benefício e pagamento; **MTE ↔ Dataprev** expressa a sustentação e o processamento associados ao programa, sem especificar protocolo técnico. **CODEFAT → MTE** representa influência normativa. **Trabalhador → SAC → Ouvidoria** é uma sequência possível de reclamação, não uma trilha obrigatória para todo usuário. **TCU → MTE** representa controle sobre o programa, e não supervisão do atendente em tempo real.

O cidadão entra com uma dúvida e sai com informação, orientação ou demanda ainda aberta. Operadores entram durante o contato. Gestão e tecnologia atuam como suporte contínuo. MTE e SINE aparecem como fronteiras de encaminhamento quando a questão excede o pagamento. Os atores de governança atuam transversalmente; sua entrada não deve ser desenhada como uma etapa que cada cidadão precisa atravessar.

## 6. Hipóteses e decisões para a entrevista

Uma hipótese é que o trabalhador precise conectar informações que pertencem a instituições diferentes. Outra é que uma resposta operacionalmente correta ainda seja incompreensível para quem não conhece a divisão de competências. Ambas exigem validação com casos e usuários. A fiscalização de 2026 do TCU registra limitações do serviço digital e problemas de integração [F10]; seu objeto é o serviço digital do MTE, portanto seus achados não medem diretamente a eficácia da URA.

As prioridades propostas são: distinguir orientação de resolução; identificar o responsável por cada encaminhamento; incluir usuários com barreiras auditivas, de leitura e de conectividade; e evitar que a eficiência do canal seja medida apenas pela duração da ligação. Falta decidir com o aluno quais atores ficam no núcleo, quais pertencem ao contexto, como representar relações ainda não comprovadas e quem manteria o mapa atualizado. O inventário não substitui essa decisão nem constitui entrevista realizada.

## Fontes consultadas

Consulta em **05/12/2026**. Os títulos e links identificam a origem; referências históricas são utilizadas com seu recorte temporal.

- **F1 — CAIXA, Perguntas frequentes sobre Seguro-Desemprego:** https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/perguntas-frequentes/paginas/default.aspx
- **F2 — CAIXA, Atendimento:** https://www.caixa.gov.br/atendimento/Paginas/default.aspx?pp=1
- **F3 — Alex Lopes Pereira, Aula 02 — Diagnóstico de Serviço Público:** https://github.com/alexlopespereira/idp_governodigital/blob/main/pdfs/aula02.pdf
- **F4 — Estudo de caso acadêmico disponibilizado no curso, Diagnóstico e Redesenho do Serviço de Atendimento do Seguro-Desemprego via URA da CAIXA:** https://github.com/alexlopespereira/idp_governodigital/blob/main/trabalho_final/seguro-desemprego-ura-caixa.pdf
- **F5 — CAIXA, Seguro-Desemprego:** https://www.caixa.gov.br/beneficios-trabalhador/seguro-desemprego/paginas/default.aspx
- **F6 — MTE, Cadastrar recurso relativo ao seguro-desemprego:** https://www.gov.br/pt-br/servicos/cadastrar-recurso-relativo-ao-seguro-desemprego
- **F7 — Câmara dos Deputados, Lei 7.998/1990, texto atualizado:** https://www2.camara.leg.br/legin/fed/lei/1990/lei-7998-11-janeiro-1990-366029-normaatualizada-pl.html
- **F8 — TCU, Acórdão 135/2024 — Plenário:** https://pesquisa.apps.tcu.gov.br/doc/acordao-completo/135/2024/Plen%C3%A1rio
- **F9 — CAIXA, Aviso de Privacidade:** https://www.caixa.gov.br/privacidade/aviso-de-privacidade/Paginas/default.aspx
- **F10 — TCU, Tribunal avalia serviço digital de seguro-desemprego para trabalhadores formais, 02/07/2026:** https://portal.tcu.gov.br/imprensa/noticias/tribunal-avalia-servico-digital-de-seguro-desemprego-para-trabalhadores-formais
