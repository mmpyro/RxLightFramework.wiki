Welcome to the **RxLightFramework** wiki!


Firstlly you need to create ViewModel which extends **ReactiveObject** class.
Next step is converting our property to IObservable object
using **ObservableFromProperty(this, t => t.Value)**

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

For sending PropertyChanged event notyfication when value was changed use **RaiseIfChanged** methods.

    public string Value
	{
		get { return _value; }
		set
		{
			RaiseIfChanged(ref _value, value);
		}
	}


Of course you might use ordinary **OnPropertyChanged** event notyfication.

	public string Value
    {
        get { return _value; }
        set
        {
            _value = value;
            OnPropertyChanged();
        }
    }

You can use all well known LINQ expression with Rx and creating chain of filtering and mapping methods.

	ObservableFromProperty(this,t => t.Value)
                .DistinctUntilChanged()
                .Where(t => !string.IsNullOrWhiteSpace(t))
                .Select(t => t.ToUpper())


ObservableFromProperty method returns IObservable object soo you can subscribe on it as well.

	ObservableFromProperty(this,t => t.Value)
                .DistinctUntilChanged()
                .Where(t => !string.IsNullOrWhiteSpace(t))
                .Select(t => t.ToUpper())
                .Subscribe(t => MessageBox.Show(t), ex => { logger.Error(ex) })
