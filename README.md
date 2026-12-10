# LexNode

Consulte processos e publicações do Judiciário brasileiro, acompanhe sua carteira e
pesquise jurisprudência com precedentes qualificados do STJ pela sua conta LexNode.
O pacote oferece cinco fluxos:

- `consultar-processo`: ler o que o acervo já guarda de um processo, atualizar a
  consulta quando pedido, retomar uma consulta anterior ou fazer a busca no
  diário pelo número, que tem custo. Quando a atualização não entrega, a
  resposta pode trazer a primeira página do acervo, sem custo nesta chamada;
- `pesquisar-jurisprudencia`: pesquisar decisões e conferir precedentes do STJ;
- `acompanhar-carteira`: mostrar como estão os processos acompanhados, pelo que
  o acervo guarda e pelo que saiu no diário de cada um, e criar e gerenciar
  acompanhamentos por processo, OAB, nome de parte, termo ou CNPJ, somente
  quando você pedir. Na Justiça do
  Trabalho, o nome de parte só casa quando o diário o publica com marca de
  pessoa jurídica;
- `conferir-novidades`: ler o que chegou dos acompanhamentos e abrir o teor
  disponível dos achados que você quiser analisar;
- `consultar-calendario`: consultar o calendário forense como referência.

Ative o plugin quando quiser usá-lo e autorize a conexão com sua conta. A conexão
usa OAuth: a senha é digitada na tela de login do LexNode, nunca na conversa. A
tela de consentimento informa a conta escolhida, as permissões e o teto diário de
créditos. O uso pode consumir créditos dessa conta; a instalação não inicia
consultas nem cria monitores.

## Instalação no Claude Code

No Claude Code 2.1.275 ou posterior, execute:

```text
/plugin install lexnode --marketplace oc-garcia/lexnode-claude-plugin
```

O marketplace deste repositório se chama `lexnode-plugins`. Depois de instalar,
ative `lexnode@lexnode-plugins` no gerenciador de plugins e autorize a conexão
OAuth quando solicitado. O pacote começa desativado por padrão. Use o gerenciador
para atualizar o marketplace e o plugin, conferir a versão instalada ou removê-lo.
Remover o plugin e revogar a conexão no LexNode são ações independentes.

Este repositório distribui o pacote para instalação direta. Sua disponibilidade
aqui não representa aprovação ou inclusão no marketplace oficial da Anthropic.

## Consultas e conteúdo

Informe o número do processo e o tribunal, ou o identificador de uma consulta
anterior. A leitura do acervo entrega o que já está disponível, com a data de cada
informação, sem pedir atualização; a atualização é uma consulta própria, que pode
continuar em segundo plano. O limite de tentativas não é uma previsão de entrega.
Quando a leitura não entrega o processo, a resposta pode incluir, sem custo
nesta chamada, a primeira página do que o acervo já guarda, com a data de cada
informação e sem as continuações. Na ficha, essa página não traz os movimentos.
O restante sai pela leitura do acervo, com o custo dela. A leitura informa até
quando o índice da fonte está lido para o tribunal; o que o tribunal registrou
depois pode ainda não ter chegado. O número que não aparece nesse índice, para
a conta, não comprova que o processo não existe. As publicações incluídas são
as já disponíveis no acervo. Ler ou consultar o processo não busca novamente o
diário nem inicia acompanhamento contínuo; a busca no diário pelo número é uma
chamada à parte, com custo, e também serve quando a leitura do processo não
entrega. As continuações permitem acessar o conteúdo completo.

Quando você pede para ver como estão os seus processos, o fluxo lê o acervo e
busca o diário pelo número de cada processo acompanhado, com o custo de cada
leitura, e começa pelo que pede ação, como intimações e prazos abertos. O estado
de um acompanhamento, como uma falha ao ler a fonte processual externa, é
informado à parte e não substitui essas leituras.

Acompanhamentos só são criados quando você pede, com o alvo confirmado, e ocupam
vagas do plano; o acompanhamento de um processo pode incluir também as publicações
do número, ocupando uma vaga de diário a mais, no limite de monitores de tema do
plano. A leitura das novidades sem filtros marca os eventos entregues como lidos
para essa conexão.

Na pesquisa jurídica, informe a questão, a matéria e eventuais limites de tribunal
ou período. Leia as decisões encontradas e confira as referências na fonte
oficial. O registro de precedentes qualificados disponível corresponde ao STJ;
não inclui automaticamente os temas de outros tribunais.

Cobertura e disponibilidade variam. A data de captura descreve o dado recebido,
sem garantir a ausência de atos posteriores. O calendário só apoia a conferência
de datas potencialmente relevantes e pode conter omissões ou defasagens. Não
calcula, valida nem certifica prazo, termo inicial ou vencimento. Qualquer
simulação é uma estimativa não validada, condicionada às premissas declaradas e
às conferências pendentes. A data no diário, isolada, não define publicação,
intimação ou termo inicial. Cabe ao advogado verificar fontes oficiais, regras e
atos aplicáveis ao caso e validar a contagem final.

## Conexão e suporte

O único serviço remoto declarado é https://api.lexnode.com.br/mcp. As skills
utilizam as ferramentas dessa conexão, sem executar scripts, instalar programas
ou ler arquivos locais. Os dados enviados nas chamadas são tratados pelo LexNode
conforme a política de privacidade, e as respostas são compartilhadas com o
assistente escolhido. Nenhuma skill cria acompanhamento sem pedido seu.

Se a sessão expirar, reconecte a conta. Se uma operação estiver indisponível por
permissão, saldo ou situação da conta, confira a informação retornada e procure
quem administra a conta ou o suporte. Revogue a conexão no portal quando quiser
encerrar seu acesso.

- [Conector LexNode](https://claude.ai/directory/lexnode)
- [Guia de conexão](https://www.lexnode.com.br/docs/agentes)
- [Suporte](https://www.lexnode.com.br/contato)
- [Privacidade](https://www.lexnode.com.br/legal/privacidade)
- [Termos](https://www.lexnode.com.br/legal/termos)

## Licença

Os arquivos deste pacote são distribuídos sob a [licença MIT](LICENSE). A licença
abrange o manifesto, as instruções e os assets incluídos neste repositório; não
licencia o motor LexNode, o serviço remoto ou conteúdo jurídico de terceiros.
O acesso ao serviço continua sujeito aos Termos e às permissões da conta.
