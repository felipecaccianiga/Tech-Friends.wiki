# Diagrama de Classe de Domínio

![diagram de classes certo](https://user-images.githubusercontent.com/56848726/113867894-74be3880-9785-11eb-8a19-0629de85fef5.png)



## 📚 Dicionário


### Cliente

<html>
    <table border="1">
        <tr>
            <td> Nome </td>
            <td> Nome do cliente para identificação.</td>
        </tr>
        <tr>
            <td> CPF </td>
            <td> Número do CPF do cliente. </td>
        </tr>
        <tr>
            <td> Endereço </td>
            <td> Endereço do cliente.</td>
        </tr>
        <tr>
            <td> Telefone </td>
            <td> Telefone do cliente para contato. </td>
        </tr>
        <tr>
            <td> E-mail </td>
            <td> E-mail do cliente para cadastro. </td>
        </tr>
    </table>
</html>

***


### Pagamento

<html>
    <table border="1">
        <tr>
            <td> Método </td>
            <td> Métodos de pagamento disponíveis na hora de fechar o pedido.</td>
        </tr>
        <tr>
            <td> Informações do cartão </td>
            <td> Informações do cartão do cliente para que a compra seja efetuada. </td>
        </tr>
    </table>    
</html>

***

### Vendedor 
<html>
    <table border="1">
        <tr>
            <td> CNPJ</td>
            <td> CNPJ da loja. </td>
        </tr>
        <tr>
            <td> Endereço </td>
            <td> Endereço da loja. </td>
        </tr>
        <tr>
            <td> Telefone </td>
            <td> Telefone da loja. </td>
        </tr>
        <tr>
            <td> E-mail </td>
            <td> E-mail da loja. </td>
        </tr>
    </table>    
</html>

***

### Produto

<html>
    <table border="1">
        <tr>
            <td> Código </td>
            <td> Código de identificação do produto. </td>
        </tr>
        <tr>
            <td> Preço </td>
            <td> Preço do produto. </td>
        </tr>
    </table>    
</html>

***

### Pedido

<html>
    <table border="1">
        <tr>
            <td> Código </td>
            <td> Código do pedido (para identificação). </td>
        </tr>
        <tr>
            <td> Código de rastreio </td>
            <td> Código de rastreio do produto. </td>
        </tr>
    </table>    
</html>

***

### Empresa de Entrega

<html>
    <table border="1">
        <tr>
            <td> Nome </td>
            <td> Nome da empresa de entrega. </td>
        </tr>
        <tr>
            <td> CNPJ </td>
            <td> CNPJ da empresa de entrega. </td>
        </tr>
        <tr>
            <td> Endereço </td>
            <td> Endereço da empresa. </td>
        </tr>
        <tr>
            <td> Telefone </td>
            <td> Telefone da empresa. </td>
        </tr>
    </table>    
</html>






