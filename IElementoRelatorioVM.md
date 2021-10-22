Esta interface permite a implementação de elementos personalizados, para a aplicação em que o componente foi instalado.

###Implementação
```csharp
public class ElementoCustomizado : IElementoRelatorioVM
{
	public string Titulo { get; set; }

        public ElementoCustomizado(string titulo){
            Titulo = titulo;
        }
	
	public string ObterHtml()
	{
		return $"<h1>{Titulo}</h1>";
	}
}
```

###Utilização
```csharp
construtorRelatorio
   .AdicionarComponenteCustomizado(new ComponenteCustomizado("Titulo customizado"));
```

