# Controle de disponibilidade de baterias

App estático para publicar no GitHub Pages. Registra bloqueios e desbloqueios de 480 painéis, mantém histórico, calcula disponibilidade, mostra gráficos interativos de CEP/BI e permite salvar e consultar um retrato diário dos bloqueios.

## Firebase configurado

O projeto Firebase `controle-de-baterias-99c69` já tem o app Web registrado, o Realtime Database criado em `us-central1` e o método de login por e-mail/senha ativado. A configuração pública do app está em `firebase-config.js`.

O banco permanece fechado para leitura e escrita até definir o UID do operador. Isso impede acesso público enquanto a conta ainda não foi criada.

### Finalizar o acesso do operador

1. No Firebase Console, abra **Authentication → Usuários → Adicionar usuário** e crie a conta do operador com e-mail e senha.
2. Copie o **UID do usuário** criado.
3. Substitua `false` em `database.rules.json` pelas regras abaixo, trocando `UID_DO_OPERADOR` pelo UID copiado:

```json
{
  "rules": {
    "availabilityApp": {
      ".read": "auth != null && auth.uid === 'UID_DO_OPERADOR'",
      ".write": "auth != null && auth.uid === 'UID_DO_OPERADOR'"
    }
  }
}
```

4. Publique essas regras em **Realtime Database → Regras** (ou use `firebase deploy --only database`).
5. Publique os arquivos no GitHub Pages. Abra o site e entre com o e-mail e a senha cadastrados.

**Não** use `auth != null` sozinho: isso permitiria que qualquer conta autenticada lesse e alterasse os registros. Para autorizar outro operador, inclua o UID dele nas expressões de leitura e gravação.

## Arquivos

- `index.html`: interface e mapa dos painéis.
- `enhancements.js`: histórico, estatísticas, carta de controle, relatório e sincronização Firebase.
- `firebase-config.js`: configuração pública do app Web Firebase.
- `database.rules.json`: regras do Realtime Database; está fechado até registrar o UID autorizado.
- `firebase.json`: configuração opcional para publicar regras/hosting pelo Firebase CLI.

## Indicadores

- Disponibilidade por bateria = (40 − painéis bloqueados) ÷ 40 × 100.
- Indisponibilidade por bateria = painéis bloqueados ÷ 40 × 100.
- Disponibilidade geral = (480 − painéis bloqueados) ÷ 480 × 100.
- A carta exibe a disponibilidade média diária das 12 baterias. Limites de controle = média da série ± 3 desvios padrão, limitados a 0% e 100%.
- O histórico começa a registrar as movimentações após esta versão. Registros já existentes podem mostrar a data inicial do bloqueio, mas datas antigas de desbloqueio não são recuperáveis.

Sem autenticação e acesso ao banco, o app mantém os dados apenas neste navegador. Use **Desbloquear** para registrar a saída no histórico; **Limpar bateria selecionada** limpa uma bateria e **Limpar todos os painéis bloqueados** limpa o conjunto inteiro. **Registrar bloqueios do dia** salva um retrato único dos bloqueios ativos na data selecionada; um novo registro na mesma data substitui o retrato anterior. A aba **Consulta diária** permite filtrar e explorar esses registros em gráficos e resumos.
