Welcome to the **RxLightFramework** wiki!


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


