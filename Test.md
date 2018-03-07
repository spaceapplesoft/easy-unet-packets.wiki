## Working with WEB client 

#### Development:
* `npm init` - to download dependencies
* `npm run dev` - to run the development server 
⚠️ By default, dev server runs on the port 8080. It might be in conflict with InnerChild server, in which case - change the port of inner child web service to 8070 or something different

#### Build:
* `npm build` - it will create distribution files in `./dist` folder.

#### Moving built files to server source:

Files from `dist` folder will need to be moved to server source as embedded files, into `Content` folder.

⚠️ Don't forget to mark files as **Embedded Resources**: Select files, and hit `Properties > Advanced > Build Action > Embedded Resource`. **All files** under `Content` directory need to be changed, not just `index.html`.

![](https://i.imgur.com/sbV9VNC.png)

## Running the server

To run the server, two additional command line arguments are needed:
* `-port` - port, through which the web client will be served
* `-selfies` - path to the folder, where selfies (helicopter shots) will be saved

For example:
`./WebService.exe -port 8080 -selfies C:\Work\Therapyu\vr-inner-child-unity\selfies\`

These args can be added either when launching through command line, or when launching through a shortcut (by editing target)

⚠️ If path contains spaces, wrap it with quotation marks

⚠️ If you run the web client development server (`npm run dev`), it will probably occupy port `8080`. In that case, change the port to something else

