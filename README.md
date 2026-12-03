# Controle de disponibilidade de baterias

App estático para publicar no GitHub Pages. Registra bloqueios e desbloqueios de 480 painéis, mantém histórico, calcula disponibilidade, mostra gráficos interativos de CEP/BI e permite salvar e consultar um retrato diário dos bloqueios.

## Firebase configurado

O projeto Firebase `controle-de-baterias-99c69` está configurado com app Web, Authentication por e-mail/senha e Realtime Database em `us-central1`. O acesso a `availabilityApp` está limitado ao UID do operador cadastrado nas regras; usuários não autenticados e outras contas não podem ler ou gravar os dados.

Para usar a sincronização, abra o site publicado e entre com o e-mail e a senha da conta operador criada no Firebase Authentication.

**Operadores adicionais:** adicione cada UID autorizado explicitamente nas regras de leitura e gravação. Não use `auth != null` sozinho, pois isso permitiria que qualquer usuário autenticado alterasse os registros.

## Arquivos

- `index.html`: interface e mapa dos painéis.
- `enhancements.js`: histórico, estatísticas, carta de controle, relatório e sincronização Firebase.
- `firebase-config.js`: configuração pública do app Web Firebase.
- `database.rules.json`: regras do Realtime Database, limitadas ao operador.
- `firebase.json`: configuração opcional para publicar regras/hosting pelo Firebase CLI.

## Indicadores

- Disponibilidade por bateria = (40 − painéis bloqueados) ÷ 40 × 100.
- Indisponibilidade por bateria = painéis bloqueados ÷ 40 × 100.
- Disponibilidade geral = (480 − painéis bloqueados) ÷ 480 × 100.
- A carta exibe a disponibilidade média diária das 12 baterias. Limites de controle = média da série ± 3 desvios padrão, limitados a 0% e 100%.
- O histórico começa a registrar as movimentações após esta versão. Registros já existentes podem mostrar a data inicial do bloqueio, mas datas antigas de desbloqueio não são recuperáveis.

Sem autenticação e acesso ao banco, o app mantém os dados apenas neste navegador. Use **Desbloquear** para registrar a saída no histórico; **Limpar bateria selecionada** limpa uma bateria e **Limpar todos os painéis bloqueados** limpa o conjunto inteiro. **Registrar bloqueios do dia** salva um retrato único dos bloqueios ativos na data selecionada; um novo registro na mesma data substitui o retrato anterior. A aba **Consulta diária** permite filtrar e explorar esses registros em gráficos e resumos.
