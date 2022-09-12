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

