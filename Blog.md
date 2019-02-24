A series of blog post that will go live

### why we choose eventstore over other datastores
in the beginning of the app I was really confused about which datastore to go with [eventstore](https://eventstore.org), [ravendb](https://ravendb.net), [postgres + marten](https://jasperfx.github.io/marten/). 

after looking at a lot of the projects and seeing all the functionality they provide
I was really loving the ravendb and [the admin panel](http://live-test.ravendb.net/studio/index.html) is total love 😍

but in terms of functionality there is a lot of [wiring](https://ravendb.net/articles/cqrs-and-event-sourcing-made-easy-with-ravendb) up todo in the beginning to get it to act like an eventstore. that felt like that would be ideal if there is wasn't something already there, but the biggest thing that drew my attention and made me finally decide to go with eventstore was I wouldn't have to worry about sagas, with the built in [event subscription](https://eventstore.org/blog/20130306/getting-started-part-3-subscriptions/) provider.

but I will write a small public project that use both the above listed projects just for fun 