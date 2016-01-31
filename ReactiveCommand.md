ReactiveCommand is a hybrid of WPF _ICommand_ and Rx _IObserver_. It means that we can bind ReactiveCommand into xaml _Command_ property. Or use it as parameter of _InvokeCommand(command)_ method. So the same code can be used when user press button or IObserver object perform next value.

