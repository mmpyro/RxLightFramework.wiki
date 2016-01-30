Welcome to the **RxLightFramework** wiki!

**RxLightFramework** allows easy using Rx with MVVM pattern.
Creating IObservable object from properties and properties from IObsevable object.
Moreover new WPF Command(Reactive command) was created which combine what is the best in WPF and RX. ICommand and IObserver interfaces. It allows you for using ReactiveComamnd as ordinary WPF Command, but also for using the same command for Rx Objects.

ViewModel which extends **ReactiveObject** class

	public class Vm : ReactiveObject
	{
		private string _value;
		public Vm(string value)
		{
			_value = value;
			ObservableFromProperty(this,t => t.Value)
                .DistinctUntilChanged()
                .Where(t => !string.IsNullOrWhiteSpace(t))
                .Select(t => t.ToUpper())
                .InvokeCommand(new ReactiveCommand<string>(t => MessageBox.Show(t), _ => true));
		}
	
		public string Value
		{
			get { return _value; }
			set
			{
				RaiseIfChanged(ref _value, value);
			}
		}
	}

Creating IObservable object from ViewModel property using **ObservableFromProperty(this,t => t.Value)**

You can use all well known LINQ expression with Rx and creating chain of filtering and mapping methods.

	ObservableFromProperty(this,t => t.Value)
                .DistinctUntilChanged()
                .Where(t => !string.IsNullOrWhiteSpace(t))
                .Select(t => t.ToUpper())


