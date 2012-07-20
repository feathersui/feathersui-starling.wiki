Let's get you started with Foxhole for Starling. 

First, please ensure that you're already familiar with the [Starling Framework](http://gamua.com/starling/). A number of helpful [Starling guides and tutorials](http://gamua.com/starling/help/) will get you started in the right direction.

Once you're familiar with Starling, please follow the steps below to set up your first Foxhole for Starling project.

1. Download the [required libraries](Required-Libraries). These include [Foxhole for Starling](https://github.com/joshtynjala/foxhole-starling/), [Starling Framework](http://gamua.com/starling/download/), [GTween](http://gskinner.com/libraries/gtween/), and [as3-signals](https://github.com/robertpenner/as3-signals). Please read the [Foxhole for Starling readme](https://github.com/joshtynjala/foxhole-starling/blob/master/README.md) file to find out which version of each library is required.
2. In Flash Builder, select the **File** menu -> **New** -> **ActionScript Mobile Project**.
3. Enter your **Project name**, **Project location** (the default is usually okay), and select an appropriate **Flex SDK version**. Then click **Next**.

    > _Adobe AIR 3.2_ is the minimum runtime version required to use Starling on a mobile device. If your Flex SDK doesn't include AIR SDK version 3.2 or newer, you will need to [download the latest version of the Adobe AIR SDK](http://www.adobe.com/go/air_sdk/) and [overlay the AIR SDK onto your Flex SDK](http://helpx.adobe.com/x-productkb/multi/troubleshoot-e-adept-request-expired.html) manually.

4. In the next section, select the appropriate mobile platform settings for iOS and Android. Often, you will not need to change anything in this section. Click **Next**.
5. In the final **Build Settings** section, add all of the required libraries to the project. You have three options.
  * Go into the **Source path** tab, and click **Add Folder...** to select the main source folders for each of the libraries.
  * If you prefer to use a compiled SWC, SWCs can be added in the **Library path** tab by clicking the **Add SWC...** button and selecting the SWC file from the file system.
  * As a final alternative, you may choose to add nothing on this tab, and instead, combine the source files for all required libraries in your project's main **src** folder.
6. Click **Finish**.
7. Open your project's **-app.xml** file. Inside the `<initialWindow>` section, add `<renderMode>direct</renderMode>`.

Your project is ready. If you're unsure how to proceed, start by using the code in the **Create your Game** section of the [Starling First Steps Tutorial](http://gamua.com/starling/first-steps/). Then take a look at the [Foxhole Getting Started Tutorial](Getting-Started). Finally, you probably want to take a peek at the [Foxhole for Starling Examples](https://github.com/joshtynjala/foxhole-starling-examples).