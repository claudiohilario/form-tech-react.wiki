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

## Validações
* As validações ficam independentes aos forms.

## Árvore de estados

## Outras
* Arranjar uma forma opcional de persistir dados no redux.
* Arranjar um sistema de Validações
* Arranjar um HOC para componentes que possam estar em qualquer lado. Por exemplo fazer o onSubmit direto.
* Arranjar uma forma para formulários complexos. Imaginemos que temos um formulário principal, e sobre ele abrem modals para selecionar outras opções.

# Componentes e Propriedades definidas.