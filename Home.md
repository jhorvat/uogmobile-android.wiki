Welcome to the uogmobile-android wiki!

Modern Android development is a lot different today than it was a few years ago and a number of extremely important libraries and paradigms have come to the forefront of development. With this in mind potential contributors should be familiar with not only Java and the Android SDK but also these libraries and paradigms as they are essential to the structure of the source.

##Model-View-Presenter
The first thing that should be discussed is the structure of each screen in the app. Default Android is generally a MVC pattern that mixes the View and the Controller together in Activities/Fragments. This is bad not only for correctly partitioning roles but also makes unit testing harder because controller logic is not contained in POJOs making an Android environment a requirement to test controllers. Model-View-Presenter is similar in structure to MVC but works a bit better for the Android use case. Essentially the Presenter class becomes responsible for everything that is not directly manipulating UI and the Activity/Fragment only worries about changing the views, delegating business logic to the presenter through method calls. An example of this pattern can be seen in `WebAdvisorLoginPresenter` and `WebAdvisorLoginFragment`. 

[Recommended reading](http://fernandocejas.com/2014/09/03/architecting-android-the-clean-way/)

![](https://upload.wikimedia.org/wikipedia/commons/d/dc/Model_View_Presenter_GUI_Design_Pattern.png)

##Dependency Injection
For a seasoned Java developer this will be nothing new but for students who have never professionally written Java code this will be a very new concept. Dependency injection affords us many things, but the main advantage is that consumers of a class do not have to worry about how to instantiate that class. It means that when unit testing we can easily mock services, or we can easily create a singleton instance of a service that handles all our API calls (see `ca.uoguelph.socs.uog_mobile.data.web_advisor.WebAdvisorService`). This project uses the de-facto standard of Android dependcy injectors [Dagger 2](https://google.github.io/dagger/) and you can see the code surrounding setting up the object graphs in the `injection` package but the code that uses Dagger is literally all over the project. Basically anytime you see `@Inject something` you're seeing Dagger and it is one of the most important pieces of the app. Honestly dependency injection is such a deep topic a paragraph isn't going to serve you well I'd recommend [this video](https://www.youtube.com/watch?v=oK_XtfXPkqw) or [this article](http://fernandocejas.com/2015/04/11/tasting-dagger-2-on-android/)

##[RxJava](https://github.com/ReactiveX/RxJava) + [RxAndroid](https://github.com/ReactiveX/RxAndroid)
This is the last paradigm we have to talk about but its also probably the biggest mental shift. RxJava is part of the massive [ReativeX project](http://reactivex.io/) and is basically a library for a better [Observer pattern](https://en.wikipedia.org/wiki/Observer_pattern). It is super useful for handling streams of data or even manipulating data into streams. 

The most basic example of RxJava in the code base is the `RxEventBus` class, which is a pub/sub pipe that is used to communicate between object instances. An example of its usage can be found in the login flow of the app.

**WebAdvisorActivity**
```java
public class WebAdvisorActivity extends BaseActivity implements HasComponent {
...
    private Subscription loggedInSub() {
        // Listen of LoggedIn objects in the event bus and launch a new Fragment when the event is received
        return bus.observeEvent(LoggedIn.class).subscribe(loggedIn -> {
            replaceFragment(R.id.frag_container,
                            TAG_WA_SCHEDULE,
                            new WebAdvisorScheduleFragment(),
                            false);
        });
    }
...
}
```

**WebAdvisorLoginPresenter**
```java
@PerActivity public class WebAdvisorLoginPresenter implements Presenter {
...
    public void login(String cookie) {
        webAdvisorSub = service.login(cookie)
                               .subscribe(user -> bus.post(new LoggedIn(user)), // Post the LoggedIn event to the bus
                                          e -> Timber.d(e, "Something failed"),
                                          () -> webAdvisorSub = RxUtils.resetSub(webAdvisorSub));
    }
}
```

RxJava when combined with RxAndroid becomes super powerful for networking operations because of RxAndroid thread tools. Every Android developer knows that you can't make network calls on the main thread, so RxAndroid gives you easy threading functions to make you Rx Observables run outside the main thread. For understanding the Rx paradigm more I'd recommend [Grokking RxJava](http://blog.danlew.net/2014/09/15/grokking-rxjava-part-1/) and [this little post](https://joluet.github.io/blog/2014/07/07/rxjava-retrofit/) that shows RxJava's networking power.

##[AutoValue](https://github.com/google/auto)
AutoValue is a new project from Google that recently hit release candidate status that attempts to ease the pain of writing POJO model objects. This can be especially tedious with data models like JSON that allow for nested objects which end up each needing a corresponding data class. Even for the small amount of data this app is pulling as of this writing there are 5 different model classes. AutoValue allows you to write to your models as abstract classes and then auto-generates concrete implementations of these classes with equals, hashCode, etc auto-generated. This however is not the true power of the library. The main advantage is that this generation is extensible so the model's also have their GSON type adapters and [Parcelable](https://developer.android.com/reference/android/os/Parcelable.html) methods auto-generated through community extensions. 

Here you can see [Schedule.java](https://github.com/jhorvat/uogmobile-android/blob/master/app/src/main/java/ca/uoguelph/socs/uog_mobile/data/web_advisor/models/Schedule.java), an example of the abstract classes AutoValue expects. Our properties are defined as methods in the class, rather than variables. This also has the benefit of making all the concrete implementations immutable which is more and more being considered best practice. The ```implements Parcelable``` ensures that the Parceling extension is used as the with the ```typeAdapterFactory``` method for the GSON generation.

```java
@AutoValue public abstract class Schedule implements Parcelable {
    @ParcelAdapter(CourseArrayListTypeAdapter.class) public abstract ArrayList<Course> courses();

    public abstract String term();

    public static Schedule create(ArrayList<Course> courses, String term) {
        return new AutoValue_Schedule(courses, term);
    }

    public static TypeAdapterFactory typeAdapterFactory() {
        return AutoValue_Schedule.typeAdapterFactory();
    }
}
```

##Other Libraries
Alright so that's the major libraries that greatly affect the project's structure but that's not all that this project is using. The other libraries that future developers should be aware of are:
- [RetroLambda](https://github.com/orfjackal/retrolambda)
- [Retrofit](https://github.com/square/retrofit) + [OkHTTP](https://github.com/square/okhttp)
- [Butterknife](https://jakewharton.github.io/butterknife/)