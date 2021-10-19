## ColunaRelatorioAttribute
Este atributo permite definir propriedades relacionadas a coluna da tabela exibida no relatório.

### Título
Permite informar in título personalizado para uma coluna específica.
```csharp
[ColunaRelatorio(Titulo = "Titulo da coluna")]
public int ColunaDoRelatorio { get; set; }
```

### Visivel