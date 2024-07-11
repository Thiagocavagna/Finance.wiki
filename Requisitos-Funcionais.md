### RF01: Adicionar Depósitos
[RF01 - Adicionar Depósitos](https://github.com/Thiagocavagna/Finance/wiki/RF01:-Adicionar-Dep%C3%B3sitos)  

| **Função**             | Acrescentar novos depósitos  |
|------------------------|--------------------------------------------------|
| **Descrição**          | O sistema deve salvar as informações do depósito em um arquivo |
| **Entradas**           | Dados do depósito, sendo eles: <br> > **Valor** <br> > **Data e Hora** <br> > **Justificativa** |
| **Origem**             | Esses dados deverão ser informados na sequência em que forem pedidos, assim que o usuário selecionar a opção equivalente no menu do terminal |
| **Saída**              | O sistema informará uma mensagem informando que o depósito foi adicionado |
| **Destino**            | Essa mensagem aparecerá no prompt quando o usuário enviar todos os dados |
| **Ação**               | Ao selecionar a opção de Adicionar Depósitos, no menu principal, o sistema solicitará os dados do depósito, em ordem, e deve verificar se o usuário preencheu as informações, caso não tenha preenchido, confirmar se o usuário deseja cadastrar com essas opções vazias. Assim que der andamento, o sistema informará a mensagem para o usuário, e o mesmo vai ter a opção de cadastrar novo depósito, ou retornar para o menu principal |
| **Pré-condição**       | O programa deverá estar em execução, e o usuário deverá ter selecionado a opção equivalente a este requisito |
| **Pós-condição**       | O depósito informado será cadastrado nos arquivos do sistema, e o usuário agora pode visualizar seus dados. |
| **Efeitos colaterais** | Nenhum. |

<br>
<br>

### RF02: Adicionar Saídas

| **Função**             | Acrescentar novas saídas na lista do usuário |
|------------------------|----------------------------------------------|
| **Descrição**          | O sistema deve salvar as informações da saída em um arquivo |
| **Entradas**           | Dados da saída, sendo eles: <br> > **Valor** <br> > **Data e Hora** <br> > **Justificativa** |
| **Origem**             | Esses dados deverão ser informados na sequência em que forem pedidos, assim que o usuário selecionar a opção equivalente no menu do terminal |
| **Saída**              | O sistema informará uma mensagem informando que a saída foi adicionada |
| **Destino**            | Essa mensagem aparecerá no prompt quando o usuário enviar todos os dados |
| **Ação**               | Ao selecionar a opção de Adicionar Saídas, no menu principal, o sistema solicitará os dados da saída, em ordem, e deve verificar se o usuário preencheu as informações, caso não tenha preenchido, confirmar se o usuário deseja cadastrar com essas opções vazias. Assim que der andamento, o sistema informará a mensagem para o usuário, e o mesmo vai ter a opção de cadastrar nova saída, ou retornar para o menu principal |
| **Pré-condição**       | O programa deverá estar em execução, e o usuário deverá ter selecionado a opção equivalente a este requisito |
| **Pós-condição**       | A saída informada será cadastrada nos arquivos do sistema, e o usuário agora pode visualizar seus dados. |
| **Efeitos colaterais** | Nenhum. |
