# Ideias e passos para a versão 0.0.1 da Biblioteca (Rascunho)

## Estrutura base do JSON
```json
{
 "form-id": {
  "values": {
    "field-name": "value"
  }
 }
}
```
## Componentes
Componente principal, `<Form />`, com os seguintes parâmetros:
* id - Identificação do formulário
* initialValues - Valores iniciais do formulário
* onSubmit - Função que passa por callback todos os dados do formulário.

```js
<Form
 id="formId",
 initialValues={{}}
 onSubmit={(values, errors) => {}}
>
 {this.formContent()}
</Form>
```

## Componentes

## Validações:

## Árvore de estados: