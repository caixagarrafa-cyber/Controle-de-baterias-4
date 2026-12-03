# Controle de disponibilidade de baterias

App estático para publicar no GitHub Pages. Registra bloqueios e desbloqueios de 480 painéis, mantém histórico, calcula disponibilidade, mostra gráficos interativos de CEP/BI, registra comentários por bateria e permite consultar os bloqueios do dia.

## Firebase configurado

O projeto Firebase `controle-de-baterias-99c69` usa app Web, Authentication por e-mail/senha e Realtime Database em `us-central1`. O banco restringe leitura e gravação ao administrador e aos usuários autorizados por ele. Bloqueios, desbloqueios, limpezas e comentários por bateria são enviados ao banco automaticamente e as sessões abertas recebem as alterações em tempo real. **Registrar bloqueios do dia** continua sendo uma confirmação adicional e salva o retrato daquele dia; não é necessário para sincronizar as alterações.

Entre no app com a conta administradora para ver **Registrar novo usuário**. Informe o e-mail e defina uma senha para a nova conta. O app cria a conta no Firebase Authentication e autoriza o UID recém-criado no Realtime Database. O cadastro é restrito ao UID administrador especificado nas regras, para evitar que qualquer pessoa que abra o site autorize contas.

## Arquivos

- `index.html`: interface e mapa dos painéis.
- `enhancements.js`: histórico, estatísticas, carta de controle, relatório, sincronização Firebase, cadastro administrativo de usuários e comentários por bateria.
- `firebase-config.js`: configuração pública do app Web Firebase.
- `database.rules.json`: regras do Realtime Database; somente o administrador pode incluir UIDs autorizados.
- `firebase.json`: configuração opcional para publicar regras/hosting pelo Firebase CLI.

## Indicadores

- Disponibilidade por bateria = (40 − painéis bloqueados) ÷ 40 × 100.
- Indisponibilidade por bateria = painéis bloqueados ÷ 40 × 100.
- Disponibilidade geral = (480 − painéis bloqueados) ÷ 480 × 100.
- A carta exibe a disponibilidade média diária das 12 baterias. Limites de controle = média da série ± 3 desvios padrão, limitados a 0% e 100%.
- O histórico começa a registrar as movimentações após esta versão. Registros já existentes podem mostrar a data inicial do bloqueio, mas datas antigas de desbloqueio não são recuperáveis.

Sem autenticação e acesso ao banco, o app mantém os dados apenas neste navegador. Use **Desbloquear** para registrar a saída no histórico; **Limpar bateria selecionada** limpa uma bateria e **Limpar todos os painéis bloqueados** limpa o conjunto inteiro. **Registrar bloqueios do dia** salva um retrato único dos bloqueios ativos na data selecionada; um novo registro na mesma data substitui o retrato anterior. A aba **Consulta diária** permite filtrar e explorar esses registros em gráficos e resumos.




