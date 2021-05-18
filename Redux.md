* [How does it work?](https://github.com/elizaveta1101/docs/wiki/Redux#how-does-it-work)
* [Installation](https://github.com/elizaveta1101/docs/wiki/Redux#installtion)
* [Store](https://github.com/elizaveta1101/docs/wiki/Redux#store)
* [Actions](https://github.com/elizaveta1101/docs/wiki/Redux#actions)
* [Reducers](https://github.com/elizaveta1101/docs/wiki/Redux#reducers)
* [Listening & Subscribing](https://github.com/elizaveta1101/docs/wiki/Redux#listening--subscribing)
* [Async Code](https://github.com/elizaveta1101/docs/wiki/Redux#async-code)
* [Code example] (https://github.com/elizaveta1101/docs/tree/master/redux)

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

```javascript
const store = createStore(
    rootReducer,
    composeWithDevTools(
        applyMiddleware(thunk, logger)
    )
);
```

# Actions
Записываем в виде функций, возвращающих объект с типом экшена и данными (необязательно)

```javascript
export function changeTheme(newTheme) {
    return {
        type: CHANGE_THEME,
        payload: newTheme
    }
}
```

Что есть что?

``type`` - тип action, устанавливаем сами

``payload`` - данные, которые надо передать в функции reducer

Все типы экшенов выносим в отдельный файл и записываем в константы (чтобы не было ошибок в выполнении при опечатках):

```javascript
./types.js

export const INCREMENT = 'INCREMENT';
export const DECREMENT = 'DECREMENT';
export const CHANGE_THEME = 'CHANGE_THEME';
export const LOCK_BTN = 'LOCK_BTN';
export const UNLOCK_BTN = 'UNLOCK_BTN';
```

# Reducers

Записываем reducers в отдельные функции. 
Структура:

```javascript
function _reducer(state = initialState, action) {
    switch (action.type) {
        case _1:
            return { ...state, changes};
        case _2:
            return { ...state, changes};
        default: return state;
    }
}
```

Объединяем все редьюсеры в один rootReducer:

```javascript
export const rootReducer = combineReducers({
    _1: _1Reducer,
    _2: _2Reducer,
    _3: _3Reducer
})
```

# Listening & Subscribing
Пример: меняем тему страницы при клике по кнопке.

```javascript
themeBtn.addEventListener('click', () => {
    const newTheme = document.body.classList.contains('light')
    ? 'dark'
    : 'light';
    store.dispatch(changeTheme(newTheme));
});
```

Что есть что?

``**changeTheme(newTheme)** - функция, возвращающая action``

``**store.dispatch()** - функция, запускающая reducer для обработки action``

# Async Code
Добавление асинхронного кода происходит в action-функции (!!! только при подключенном **thunk middleware**). Пример:

```javascript
export function asyncIncrement() {
    return function (dispatch) {
        dispatch(lockBtn());
        setTimeout(() => {
            dispatch(increment());
            dispatch(unlockBtn());
        }, 2000);
    }
}
```