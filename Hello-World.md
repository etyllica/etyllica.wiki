Following the first Tutorial, found in Etyllica/examples

First, you have to choose if your application is an Applet or Frame

Etyllica class extends Applet, so our Tutorial1 class is an Applet too.
```
public class Tutorial1 extends Etyllica {
```

The serial is generated only to avoid warnings.
```
private static final long serialVersionUID = 1L;
```

The parameters passed on super method, are Width and Height, setting the size of your Application.
Hint: The constructor can't have parameters.

```
public Tutorial1() {
	super(800, 600);
}
```

Start Game is called on Etyllica's initialization, the method setMainApplication is obrigatory, as parameter receive an Application Instance.

```
@Override
public void startGame() {
		
	//Etyllica tries to find the resources as your Application should be
	//To avoid this you should put your /assets/images in /YourProject/bin/examples/etyllica/tutorial1/
		
	//"Upping" three directories we have /YourProject/bin/assets/images
	String s = getClass().getResource("").toString();
	setPath(s+"../../../");
		
	setMainApplication(new HelloWorld(w,h));
}
```

The full code:

```
package examples.etyllica.tutorial1;

import br.com.etyllica.Etyllica;
import examples.etyllica.tutorial1.application.HelloWorld;

public class Tutorial1 extends Etyllica {

	private static final long serialVersionUID = 1L;

	public Tutorial1() {
		super(800, 600);
	}
	
	@Override
	public void startGame() {
		
		//Etyllica tries to find the resources as your Application should be
		//To avoid this you should put your /res/images in /Project/bin/examples/etyllica/tutorial1/
		
		//Upping three directories we have /Project/bin/res/images
		String s = getClass().getResource("").toString();
		setPath(s+"../../../");
		
		setMainApplication(new HelloWorld(w,h));
	}
	
}
```