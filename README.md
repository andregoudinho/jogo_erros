# Jogo Caça aos Erros
O intuito é analisar o código, executar o sistema, identificar os problemas e realizar as correções necessárias.

## Erros encontrados no código 1
### 3 erros de Sintaxe:
- Na linha 11, faltou ";". Sem isso, o PHP gera erro de sintaxe. 
```
die("Erro na conexão: " . $conn->connect_error)
```

- Na linha 55, faltou ";". Sem isso, o PHP gera erro de sintaxe.
```
$stmt->bind_param("ssi", $nome, $email, $id)
```

- Na linha 64, faltou ";". Sem isso, o PHP gera erro de sintaxe.
```
$resultado = $conn->query($sql)
```

### Falha de Segurança
- A exibição dos dados cadastrados, como: 
```
<?= $usuario['nome'] ?>
```
```
<?= $usuario['email'] ?>
```

Deveria estar de forma mais segura, como: 
```
<?= htmlspecialchars($usuario['nome']) ?>
```
```
<?= htmlspecialchars($usuario['email']) ?>
```

### Funcionalidade que precisa ser analisada e validada
- Funcionalidade que merece essa análise é o editar
- O código possui a parte responsável por receber a edição:
```
if (isset($_POST['editar'])) {

    $id = $_POST['id'];
    $nome = $_POST['nome'];
    $email = $_POST['email'];

    $sql = "UPDATE usuarios SET nome = ?, email = ? WHERE id = ?";
    $stmt = $conn->prepare($sql);

    $stmt->bind_param("ssi", $nome, $email, $id);
    $stmt->execute();

    header("Location: index.php");
    exit;
}
```
Porém, no HTML não existe um formulário ou algum botão para editar os usuários. Por isso é necessário verificar.

### Prepared Statements 
- O código utiliza prepared statements corretamente, por exemplo: 
```
$sql = "INSERT INTO usuarios (nome, email) VALUES (?, ?)";
$stmt = $conn->prepare($sql);
$stmt->bind_param("ss", $nome, $email);
$stmt->execute();
```
- Os "?" serão substituídos pelos valores posteriormente

## Erros encontrados no código 2
### 3 erros de sintaxe
- Na linha 11, faltou ";". Sem isso, o PHP gera erro de sintaxe. 
```
die("Erro na conexão: " . $conn->connect_error)
```

- Na linha 55, faltou ";". Sem isso, o PHP gera erro de sintaxe.
```
$stmt->bind_param("ssi", $nome, $email, $id)
```

- Na linha 64, faltou ";". Sem isso, o PHP gera erro de sintaxe.
```
$resultado = $conn->query($sql)
```

### Falha de Segurança
- A exibição dos dados cadastrados, como: 
```
<?= $usuario['nome'] ?>
```
```
<?= $usuario['email'] ?>
```

Deveria estar de forma mais segura, como: 
```
<?= htmlspecialchars($usuario['nome']) ?>
```
```
<?= htmlspecialchars($usuario['email']) ?>
```

