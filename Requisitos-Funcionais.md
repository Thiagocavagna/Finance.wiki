### RF01: Adicionar Depósitos
[RF01 - Adicionar Depósitos](https://github.com/Thiagocavagna/Finance/wiki/Requisitos-Funcionais#rf01-adicionar-dep%C3%B3sitos)  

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