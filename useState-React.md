### useState
A função _useState()_ recebe um parâmetro que é o estado inicial do componente:
```
useSate(1)
```
Assim que chamada, ela retorna uma Array, contendo esse valor inicial, e uma nova função para atualizar esse valor:
```
const array = useState(1)
  console.log(array)
```
Resultado no console:

![image](https://github.com/user-attachments/assets/eb74657d-420f-441c-9a5f-5d201a3b61b6)

Usando desestruturação de Arrys, podemos acessá-los da seguinte forma:
```
const [state,setState] = useState(1)
```

Onde _state_ recebe o valor definido em _useState(1)_ e _setState_ será uma função chamada para atualizar esse valor