# F.A.Q. Ru

<a name="1"></a>

* Q: _Что делать если игра вылетает?_
* A: Писать [сюда](https://github.com/KirboGames/S.A.U.W.-/issues/new/choose)

<a name="2"></a>

* Q: _Как скачать игру?_
* A:

Android:

```shell
git clone https://github.com/KirboGames/S.A.U.W.-
bash gradlew android:dist
```

В windows не надо использовать `bash`, просто `gradlew android:dist`

Desktop:

```shell
git clone https://github.com/KirboGames/S.A.U.W.-
bash gradlew desktop:dist
java -jar desktop/build/libs/i-dont-know-file-name.jar
```