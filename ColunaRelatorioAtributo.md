## ColunaRelatorioAttribute
Este atributo permite definir propriedades relacionadas a coluna da tabela exibida no relatório.

### Título
Permite informar um título personalizado para uma coluna específica.
```csharp
[ColunaRelatorio(Titulo = "Titulo da coluna")]
public int ColunaDoRelatorio { get; set; }
```

### Visivel
Permite ocultar uma coluna.
```csharp
[ColunaRelatorio(Visivel = false)]
public int ColunaDoRelatorio { get; set; }
```