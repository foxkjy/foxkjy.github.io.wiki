# RxJava: Reactive Extensions for the JVM

<a href='https://travis-ci.org/ReactiveX/RxJava/builds'><img src='https://travis-ci.org/ReactiveX/RxJava.svg?branch=3.x'></a>
[![codecov.io](http://codecov.io/github/ReactiveX/RxJava/coverage.svg?branch=3.x)](https://codecov.io/gh/ReactiveX/RxJava/branch/3.x)
[![Maven Central](https://maven-badges.herokuapp.com/maven-central/io.reactivex.rxjava3/rxjava/badge.svg)](https://maven-badges.herokuapp.com/maven-central/io.reactivex.rxjava3/rxjava)

[[RxJava|RxJava: JVM용 Reactive Extensions]] 는 Java 로 구현한 [Reactive Extensions](http://reactivex.io/) 로, observable sequences 를 이용하여 비동기 및 이벤트-기반 프로그램을 작성하기 위한 라이브러리이다.

RxJava는 [옵저버 패턴(Observer pattern)](http://en.wikipedia.org/wiki/Observer_pattern) 을 확장하여 데이터/이벤트 시퀀스를 지원하고 여러 시퀀스들을 선언적으로 조합하여 구성 할 수 있는 연산자들을 추가하였으며, 동시에 추상화를 통해 low-level threading, synchronization, thread-safety 및 concurrent data structures 와 같은 고민거리들을 날려버렸다.

#### Version 3.x ([Javadoc](http://reactivex.io/RxJava/3.x/javadoc/))

- single dependency: [Reactive-Streams](https://github.com/reactive-streams/reactive-streams-jvm)  
- continued support for Java 6+ & [Android](https://github.com/ReactiveX/RxAndroid) 2.3+
- fixed API mistakes and many limits of RxJava 2
- intended to be a replacement for RxJava 2 with relatively few binary incompatible changes
- Java 8 lambda-friendly API
- non-opinionated about the source of concurrency (threads, pools, event loops, fibers, actors, etc.)
- async or synchronous execution
- virtual time and schedulers for parameterized concurrency
- test and diagnostic support via test schedulers, test consumers and plugin hooks

Learn more about RxJava in general on the <a href="https://github.com/ReactiveX/RxJava/wiki">Wiki Home</a>.