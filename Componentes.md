# Componentes
## Componente `<Form />`
Este é o componente principal do sistema dos formulários.

| Propriedade | Tipo | Descrição | Exemplo |
|-------------|------|-----------|---------|
|id           |string| Nome de Identificação fo formulário| `form-x`|
|initialValues|Object| Valores Iniciais do formulário NOTA: Colocar esta propriedade em todos os componentes individualmente `value="Name"`| `{ fieldName: 'Value' }`|
|onSubmit|Funcion|Função de Callback executada ao fazer submit|`handleOnSubmitForm = (values, error) => {}`|

## Estrutura dos componentes filhos

