* [How does it work?](https://github.com/elizaveta1101/docs/wiki/Redux#how-does-it-work)
* [Installation](https://github.com/elizaveta1101/docs/wiki/Redux#installtion)
* [Store](https://github.com/elizaveta1101/docs/wiki/Redux#store)
* [Actions](https://github.com/elizaveta1101/docs/wiki/Redux#actions)
* [Reducers](https://github.com/elizaveta1101/docs/wiki/Redux#reducers)
* [Listening & Subscribing](https://github.com/elizaveta1101/docs/wiki/Redux#listening--subscribing)
# How does it work?

![Data-flow](https://github.com/elizaveta1101/docs/blob/master/images/data-flow.png)

# Installation 

## **Redux**
`npm i redux`

## **Redux Devtools Extension**
Расширение для браузера. Позволяет при инициализации хранилища не добавлять лишнюю строчку.

`npm i redux-devtools-extension`

## **Redux Middlewares**

* Redux thunk 

Для добавления асинхронного кода в actions

`npm i redux-thunk`

* Redux logger

Для вывода в консоль состояния приложения после каждого изменения.

`npm i redux-logger`

# Store
Store содержит в себе информацию по всем состояниям  

## Initiallization 

```javascipt
const store = createStore(
    rootReducer,
    composeWithDevTools(
        applyMiddleware(thunk, logger)
    )
);
```

# Actions

# Reducers

# Listening & Subscribing
Пример: меняем состояние при клике по кнопке.

```
addBtn.addEventListener('click', () => {
    store.dispatch(increment());
}); 
```

Что есть что?

``increment() - функция, возвращающая объект экшен``

``store.dispatch() - функция для запуска обработки экшена редьюсерами``