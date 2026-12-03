# useReducer

Хук useReducer позволяет работать с редьюсерами в React, чтобы упростить чтение и понимание кода и вынести логику в отдельный файл. Редьюсер (reducer) — это чистая функция, которая принимает предыдущее состояние, выполняет преобразование и возвращает следующее состояние. Далее мы познакомимся с редьюсерами уже в Redux.

https://www.youtube.com/watch?v=jdMoOzoZNhY

## Резюме

Функция-редьюсер принимает state и action, где action – это объект с полями:

- type, который хранит тип события в виде строки – “name_changed” и ‘'age_changed’';

- с данными для обновления стейта – action.nextName и action.nextAge.

```javascript
function reducer(state, action) {
    switch (action.type) {
        case 'name_changed': {
            return {
                …state,
                name: action.nextName,
            };
        }
        case 'age_increment’': {
            return {
                …state,
                age: state.age + 1,
            };
        }
    }
    throw Error('Unknown action: ' + action.type);
}
```

Пример использования хука useReducer:

```javascript
function Form() {

    const [state, dispatch] = useReducer(reducer, {

        name: 'James',

        age: 42,

    });



    const handleNameChange = (e) => {

        dispatch({

            type: 'name_changed’',

            nextName: e.target.value,

        });

    }

    const handleAgeIncrement = (e) => {

        dispatch({

            type: 'age_increment’',

        });

    }

    // ...

}
```

**Примечание:** часто данные для обновления стейта кладут в action.payload, чтобы отделить их от метаданных об action:

```javascript
function reducer(state, action) {
    switch (action.type) {
        case 'name_changed': {
            return {
                …state,
                …action.payload,
            };
        }
        case 'age_increment’': {
            return {
                …state,
                age: state.age + 1,
            };
        }
    }
    throw Error('Unknown action: ' + action.type);
}
```

Пример использования компонента **Form** с payload:

```javascript

function Form() {
    const [state, dispatch] = useReducer(reducer, {
        name: 'James',
        age: 42,
    });

    const handleNameChange = (e) => {
        dispatch({
            type: 'name_changed’',
            payload: {
                name: e.target.value,
            }
        });
    }

    const handleAgeIncrement = (e) => {
        dispatch({
            type: 'age_increment’',
        });
    }

    // ...
}
```

## Дополнительно

- https://reactdev.ru/learn/extracting-state-logic-into-a-reducer/
- https://www.sumologic.com/blog/react-hook-typescript
