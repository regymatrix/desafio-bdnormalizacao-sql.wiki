**# Desafio de Normalização de Banco de Dados**

Para alunos e interessados em práticar suas habilidades em implementação de banco de dados usando O SQL Server. 

## Cenário

O bando de dados disponibilizado no script **StoreRTD** contém três tabelas: normalizacao, tipoacomodacao, valoresdiarias. Trata-se de um sistema de reserva de hotel (quartos). A tabela normalização contém dados de vários processos e precisa ser desmembrada para tender as regras de normalização de banco de dados conforme imagem a seguir e  proposta de novo dicionário de dados ( mais detalhes abaixo).

Veja no link como deve ficar a nova estrutura do banco de dados: [Visualizar DER](https://drive.google.com/file/d/1yXQwQB_h2-wOI2ixBiSiZ_jcWtsAwhNK/view?usp=sharing)

## Missão
Você deve reestruturar a novo banco  (StoreRTD.sql) de dados seguindo as regras de normalização e evitando o máximo a perda de informações (tuplas). Importante reforçar que cada nova tabela (Cliente, Compra e itens compra) precisam estarem com dados reaproveitados da tabela normalização e agora relacionados. Logo, deve também respeitar:
    1. Grau de relacionamento 
    2. Integridade referencial
    3. Dicionário de dados:

### Tabela Cliente
<htm>
  <head>
  </head>
  <body>
      <table>
         <tr>
            <td>Campo</td>
            <td>Detalhes</td>
         </tr>
          <tr>
            <td>CODIGO</td>
            <td>Não se repete; gerado automaticamente e em sequência de 2 em 2. A regra de sequência deve ser aplicada para inserção de novos dados. Os clientes importados devem continuar com seus códigos.</td>
         </tr>
         <tr>
            <td>NOME</td>
            <td>obrigatório</td>
         </tr>
         <tr>
            <td>CPF</td>
            <td>Não se repete; obrigatório </td>
         </tr>
         <tr>
            <td>EMAIL</td>
            <td>Pode repetir</td>
         </tr>
      </table>
  </body>
<html>

### Tabela Compra
<htm>
  <head>
  </head>
  <body>
      <table>
         <tr>
            <td>Campo</td>
            <td>Detalhes</td>
         </tr>
          <tr>
            <td>CODIGO</td>
            <td>Não se repete; gerado automaticamente..</td>
         </tr>
         <tr>
            <td>CPFDOCLIENTE</td>
            <td>Somente cadastrados na tabela cliente. </td>
         </tr>
         <tr>
            <td>DATACOMPRA</td>
            <td>Só permite valores maiores ou igual a hoje. (obrigatório)</td>
         </tr>
         <tr>
            <td>STATUS</td>
            <td>Status da Compra</td>
         </tr>
      </table>
  </body>
<html>

### Tabela ItensCompra
<htm>
  <head>
  </head>
  <body>
      <table>
         <tr>
            <td>Campo</td>
            <td>Detalhes</td>
         </tr>
          <tr>
            <td>CODIGO</td>
            <td>Não se repete; gerado automaticamente..</td>
         </tr>
         <tr>
            <td>TIPOQUARTO</td>
            <td>Somente os cadastrados na tabela TIPOACOMODACAO. </td>
         </tr>
         <tr>
            <td>VALORITEM</td>
            <td>Valor da reserva (total no período escolhido)  de acordo com o tipo de compra(individual, duplo, triplo). Os valores estão disponibilizados na tabela ValoresDiarias.
Observação: em uma reserva de 01/11 à 05/11, é contabilizado quatro diárias.
</td>
         </tr>
         <tr>
            <td>CODIGOCOMPRA</td>
            <td>Somente os cadastrados na tabela compra </td>
         </tr>
   <tr>
            <td>TIPOCOMPRA</td>
            <td>Aceitar somente o conjunto de valores x ={individual, duplo, triplo} (Não considerar crianças) </td>
         </tr>
      </table>
  </body>
<html>

### INFORMAÇÕES IMPORTANTES

Depois de normalizados, os dados devem estar relacionados com suas respectivas relações. As compras sempre deverão estar relacionadas aos clientes. Na reestruturação não poderá haver perda de compras e seus respectivos itens.


### DataFiles
   StoreRTD.sql (Faça o donwload do arquivo), ou cópia do repositório.

### Entrega final do Desafio
   Você não precisa entregar o desafio para correção. Vou deixar aqui a Rubrica dos pontos que podem ser avaliados, no entanto não se limite a essa lista. Tente fazer sempre o melhor.

## Rubrica

1. Banco de dados StoreRTD é criado com o script entregue pelo aluno automaticamente e sem nenhuma intervenção humana de ajuste em código.
2. Tabela Cliente criada e com seus 4 campos definidos.
3. Tipos de dados da tabela cliente para cada campo de acordo com o dicionário de dados.
4. Tabela Compra criada e com seus 4 campos definidos.
5. Tipos de dados da tabela Compra para cada campo de acordo com o dicionário de dados.
6. O campo data da compra só aceita valores maiores ou igual a hoje (tabela compra)
7. Na tabela ItensCompra o campo tipo de compra só aceita os valores  x ={individual, duplo, triplo} (Não considerar crianças).
8. A tabela clientes contém todos os clientes existente na tabela origem Normalizacao.
9. A tabela compra contém todos as compras existente na tabela origem Normalizacao.
10. A tabela itensCompra contém todas os itens da compra existente na tabela origem Normalizacao


## DICAS DE OURO
Use a estratégia Insert - select para importar dados de uma tabela para outra. Você vai precisar transferir dados da tabela normalização para cliente, compra  e itenscompra.

Veja exemplo no w3School: https://www.w3schools.com/sql/sql_insert_into_select.asp



**Good Luck!**
