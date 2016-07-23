ReactiveCommand is a hybrid of WPF _ICommand_ and Rx _IObserver_. It means that we can bind ReactiveCommand into xaml _Command_ property. Or use it as parameter of _InvokeCommand(command)_ method. So the same code can be used when user press button or IObserver object perform next value.
```cs
	public class ReactiveCommand<T> : ICommand, IObserver<T>
	{
	  ...
	}
```
ReactiveCommand offers a few overloaded constructors. Is necessary to define _execute_ and _can execute_ methods.
These methods behaves like normal WPF ICommand methods.
```cs
        public ReactiveCommand(Action<T> execute, Predicate<T> canExecute , Action<Exception> onErroAction, Action onComplete)
        public ReactiveCommand(Action<T> execute, Predicate<T> canExecute ) : this(execute, canExecute ,exception => { }, () => { })
        public ReactiveCommand(Action<T> execute, Predicate<T> canExecute, Action onComplete) : this(execute, canExecute ,exception => { },onComplete)
        public ReactiveCommand(Action<T> execute, Predicate<T> canExecute, Action<Exception> onErroAction) : this(execute, canExecute,onErroAction,() => {})
```
Usage:
Creating ReactiveCommand and invoking them methods explicitly.
```cs
	ICommand rxCommand = new ReactiveCommand<string>(t => Console.WriteLine, _ => true);
	bool canExecute = rxCommand.CanExecute(null);
	rxCommand.Execute(expected);
```
***
Binding ReactiveCommand into xaml

	<Button Content="Click me" Command="{Binding rxCommand}"/>
***
ReactiveCommand used as _IObservable_
```cs
    ICommand rxCommand = new ReactiveCommand<string>(t => Console.WriteLine, _ => true);
    ObservableFromProperty(this, t => t.Value)
        .DistinctUntilChanged()
        .Where(t => !string.IsNullOrWhiteSpace(t))
        .Select(t => t.ToUpper())
        .Throttle(TimeSpan.FromSeconds(1))
        .InvokeCommand(rxCommand);
```