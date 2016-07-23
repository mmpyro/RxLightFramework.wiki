Firstly you need to create ViewModel which extends ReactiveObject class. Convert **IObservable** object into **PropertyObserver** using _ToProperty_ extension method.  Next step is creating a property which is binding with View and return inside getter section _Value_ property of PropertyObserver object.
```cs
    public class Vm : ReactiveObject
    {
        private PropertyObserver<Vm,long> _interval;

        public long Interval
        {
            get
            {
                return _interval.Value;
            }
        }

        public Vm()
        {
            var obs = Observable.Interval(TimeSpan.FromSeconds(1));
            _interval = obs.ToProperty(this, t => t.Interval);
        }
    }
```
***

    <TextBlock Text="{Binding Interval, Mode=OneWay}"/>

When Observable object perform new value PropertyChanged event notification is automatically invokes.

It isn't necessary to ObserveOnDispatcher when SubscribeOn method works on different thread than Dispatcher.
```cs
    var obs = Observable.Merge(Observable.Interval(TimeSpan.FromSeconds(1)),
                Observable.Interval(TimeSpan.FromMilliseconds(300)).Select(t => t + 100));
    _interval = obs.SubscribeOn(NewThreadScheduler.Default).ToProperty(this, t => t.Interval);
```