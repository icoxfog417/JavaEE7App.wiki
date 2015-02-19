# Setup

* Java SDK
* Wildfly (JavaEE7 server)
* Eclipse (Eclipse IDE for Java EE Developers)
 * [JBoss Tools](http://masatoshitada.hatenadiary.jp/entry/2014/06/27/183353)

Optional
* Gradle
* [Eclipse Gradle IDE Pack](http://dukelab.hatenablog.com/entry/2014/06/28/150608)

Set PATH and JAVA_HOME, and register SDK in Eclipse.

# Introduction to JavaEE

* [Java EEを説明してみる #javaee](http://irof.hateblo.jp/entries/2014/12/02)
* [JavaEEをはじめよう！](http://qiita.com/tkxlab/items/3c0d4073defacb1215f5)
* [Java EE 7はどこが変わった？ そしてJava EE 8はどう変わる？](http://builder.japan.zdnet.com/sp_oracle/weblogic/35050318/)

JavaEE Samples

* [javaee-samples/javaee7-samples](https://github.com/javaee-samples/javaee7-samples)
* [javaee-samples/javaee7-eclipse](https://github.com/javaee-samples/javaee7-eclipse)

## JSF
JSF (and Backing Bean) is view architecture that replaces JSP/Servlet.

* [JSF code sample](https://github.com/javaee-samples/javaee7-samples/tree/master/jsf)
* [resource access](http://d.hatena.ne.jp/Yosuke_Taka/20111218/1324184626)
* [8.9 HTML5-Friendly Markup](https://docs.oracle.com/javaee/7/tutorial/jsf-facelets009.htm)

## JAX-RS
JAX-RS is useful architecture to make RESTful api.

* [Chapter 3. JAX-RS Application, Resources and Sub-Resources](https://jersey.java.net/documentation/latest/jaxrs-resources.html)

* [Java EE 7 and JAX-RS 2.0](http://orablogs-jp.blogspot.jp/2013/04/java-ee-7-and-jax-rs-20.html)
* [ClientAPI事始めAdd Star (JAX-RS2.0)](http://d.hatena.ne.jp/gloryof/20130901/1378024599)

# Web API

* [Rakuten](https://webservice.rakuten.co.jp/api/hoteldetailsearch/)
* [Google Map](https://developers.google.com/maps/documentation/javascript/tutorial?hl=ja)

# Gradle

Set PATH and GRADLE_HOME.  
Set proxy for Gradle([20.2. Accessing the web via a proxy](https://gradle.org/docs/current/userguide/build_environment.html)). Use `gradle.properties` at `(user directory)/.gradle` (if you don't see the file, please create it).

* [Chapter 23. The Java Plugin](http://gradle.org/docs/current/userguide/java_plugin.html)
* [Gradle's feature detail](http://qiita.com/vvakame/items/83366fbfa47562fafbf4?utm_content=buffer923a3&utm_medium=social&utm_source=twitter.com&utm_campaign=buffer)
* [GradleとEclipseを使う場合のTipsをいくつか紹介](http://wadahiro.hatenablog.com/entry/20120321/1332287707#f3)

## Code templates

* [Eclipse で Java EE 開発してる人が Gradle の門を叩く](http://create-something.hatenadiary.jp/entry/2014/10/05/205729)
* [martin-welss/jtrack-ee7](https://github.com/martin-welss/jtrack-ee7)
* [pugang/minimal-java-webapp-gradle](https://github.com/pugang/minimal-java-webapp-gradle) !3years ago
* [agaber/java-webapp-template](https://github.com/agaber/java-webapp-template)
* [JavaでWebアプリケーション〜Gradleでビルド〜](http://yamabuki.jp.net/2013/10/28/gradle-java-web%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3/)

# Other Libraries

## Lombok

* [Install](http://projectlombok.org/download.html)
* [Java特有の冗長なコードを簡潔に記述する「Lombok」](http://codezine.jp/article/detail/7274)

## Jackson (Json parser)

* [Jackson JSON Processor](http://so-zou.jp/software/tech/programming/java/package/json/jackson.htm)
* [Java：JacksonをつかってJSONを読み込む](http://www.hiihah.info/index.php?Java%EF%BC%9AJackson%E3%82%92%E3%81%A4%E3%81%8B%E3%81%A3%E3%81%A6JSON%E3%82%92%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%82%80)
* [Jackson使い方メモ](http://qiita.com/opengl-8080/items/b613b9b3bc5d796c840c)
