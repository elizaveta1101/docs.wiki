* [Installation](https://github.com/elizaveta1101/docs/wiki/React-Redux#installtion)
* [Store](https://github.com/elizaveta1101/docs/wiki/React-Redux#store)
* [Actions](https://github.com/elizaveta1101/docs/wiki/React-Redux#actions)
* [Reducers](https://github.com/elizaveta1101/docs/wiki/React-Redux#reducers)
* [Listening & Subscribing](https://github.com/elizaveta1101/docs/wiki/React-Redux#listening--subscribing)
  * [С помощью ``mapdispatchtoprops``, ``mapstatetoprops`` и ``connect``](https://github.com/elizaveta1101/docs/wiki/React-Redux#using-mapdispatchtoprops-mapstatetoprops-connect)
    * [Class component](https://github.com/elizaveta1101/docs/wiki/React-Redux#class-component-example)
    * [Functional component](https://github.com/elizaveta1101/docs/wiki/React-Redux#functional-component-example)
  * [С помощью ``usedispatch`` и ``useselector``](https://github.com/elizaveta1101/docs/wiki/React-Redux#using-usedispatch-useselector)
* [Async Code](https://github.com/elizaveta1101/docs/wiki/React-Redux#async-code)
  * [С помощью ``redux-thunk``](https://github.com/elizaveta1101/docs/wiki/React-Redux#using-redux-thunk)
  * [С помощью ``redux-saga``](https://github.com/elizaveta1101/docs/wiki/React-Redux#using-redux-saga)
* [Code example] (https://github.com/elizaveta1101/docs/tree/master/react-redux)

# Installation 

## **React**
`npm i react react-dom`

## **Redux**
`npm i react-redux`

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

Компонент <App /> перед добавлением в render() надо обернуть в Provider (react-redux) для связи компонент с хранилищем состояния приложения. 

```javascript
const app = (
  <Provider store={store}>
    <App />
  </Provider>
)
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

## Using mapDispatchToProps, mapStateToProps, connect
### _Class component example:_
Создаем класс как обычно, однако теперь прежде чем добавить dispatch в функцию, необходимо его "конвертировать" в props компонента:

```javascript
const mapDispatchToProps = {
    createPost, showAlert
} 
```

Также для получения данных из состояния приложения (созданного store), необходимо их "конвертировать" в props компонента: 

```javascript
const mapStateToProps = state => ({
    alert: state.app.alert
})
```
Экспорт компонента:

```javascript
import { connect } from 'react-redux'
--//--//--//--
export default connect(mapStateToProps, mapDispatchToProps)(PostForm)
```

где mapStateToProps - функция, добавляющая указанные состояния store в props 
    mapDispatchToProps - объект с dispatch, которые надо добавить в props 
    connect - функция из react-redux

### _Functional component example:_
Все делается аналогично:

```javascript
const Posts = ({ syncPosts }) => {
    if (!syncPosts.length) {
        return <p className="text-center">Постов пока нет</p>
    }
    return syncPosts.map(post => <Post post={post} key={post.id} />)
}

const mapStateToProps = state => {
    return {
        syncPosts: state.posts.posts
    }
}

export default connect(mapStateToProps, null)(Posts)
```

## Using useDispatch, useSelector
Получаем необходимые параметры из store внутри компоненты, экспортируем саму компоненту (не используем функцию connect).
Для получения данных внутри компоненты нужны функции из react-redux

```javascript
import { useDispatch, useSelector } from 'react-redux'
--//--//--//--
Comp = () => {
   const dispatch = useDispatch()
   const data= useSelector(state => state.[pathToData])
}
```
Пример компоненты:

```javascript
export default () => {
    const dispatch = useDispatch()
    const posts = useSelector(state => state.posts.fetchedPosts)
    const loading = useSelector(state => state.app.loading)

    if (loading) {
        return <Loader />
    }

    if (!posts.length) {
        return <button 
            className="btn btn-primary"
            onClick={()=>{dispatch(fetchPosts())}}
        >Загрузить</button>
    }
    return posts.map(post => <Post post={post} key={post.id} />)
}
```

# Async Code
Добавление асинхронного кода происходит двумя способами

## using redux-thunk
В action добавляется асинхронный код

```javascript
export function fetchPosts() {
    return async dispatch => {
        try {
            dispatch(showLoader());
            const response = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=5');
            const json = await response.json();
            setTimeout(() => {
                dispatch({ type: FETCH_POSTS, payload: json });
                dispatch(hideLoader());
            }, 500);
        } catch {
            dispatch(showAlert('Ошибка!! Данные не были найдены'));
            dispatch(hideLoader());
        }
    }
}
```

## using redux-saga

Асинхронный код выносится отдельно

### Installation
```npm i redux-saga```

Добавить в ``index.js``

```javascript
import createSagaMiddleware from 'redux-saga'
```

Добавить sagaMiddleware в список со всеми middleware

```javascript
const saga = createSagaMiddleware()

const store = createStore(
  rootReducer,
  composeWithDevTools(
    applyMiddleware(thunk, saga)
  )
)

saga.run(sagaWatcher)
```

где ``sagaWatcher`` - функция-генератор, которую пишем сами в отдельном файле ``sagas.js`` (см. ниже)

Файл ``sagas.js``

```javascript
import {takeEvery, put, call} from 'redux-sags/effects'
import { hideLoader, showAlert, showLoader } from './actions'
import { FETCH_POSTS, REQUEST_POSTS } from './types'

export function* sagaWatcher() {
    yield takeEvery(REQUEST_POSTS, sagaWorker)
}

function* sagaWorker() {
    try {
        yield put(showLoader())
        const payload = yield call(fetchPosts)
        yield put({ type: FETCH_POSTS, payload})
        yield put(hideLoader())
    } catch (e) {
        yield put(showAlert('Ошибка!! Данные не были найдены'));
        yield put(hideLoader());
    }
    
}

async function fetchPosts() {
    const response = await fetch('https://jsonplaceholder.typicode.com/posts?_limit=5');
    return await response.json();
}
```