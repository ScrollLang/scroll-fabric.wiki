Creating an addon is fairly simple for Scroll. It does not depend on any of the server software.
All your main class requires is an `initAddon` method with no parameters.
```java
package com.skriptlang.scroll.example;

import java.io.IOException;
import java.net.URISyntaxException;

import com.skriptlang.scroll.Scroll;
import com.skriptlang.scroll.ScrollAddon;

import io.github.syst3ms.skriptparser.util.FileUtils;

public class ExampleAddon extends ScrollAddon {

	protected ExampleAddon() {
		super("Example");
	}

	@Override
	protected void initAddon() {
		// Called before Scroll has registered it's own syntaxes.
		// skript-parser has been enabled at this point.
		// Setup your configuration files here.
	}

	@Override
	protected void startRegistration() {
		// Start registering your syntaxes in this block.
		try {
			FileUtils.loadClasses(FileUtils.getJarFile(ExampleAddon.class), "me.limeglass.example", "elements");
		} catch (IOException | URISyntaxException exception) {
			Scroll.printException(exception, "Failed to initalize ExampleAddon classes.");
		}
	}

}

```