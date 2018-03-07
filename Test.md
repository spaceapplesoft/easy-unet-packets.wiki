## Working with WEB client 

Development:
* `npm init` - to download dependencies
* `npm run dev` - to run the development server 
⚠️ By default, dev server runs on the port 8080. It might be in conflict with InnerChild server, in which case - change the port of inner child web service to 8070 or something different

Building:
* `npm build` - it will create distribution files in `./dist` folder.

### Running the server

To run the server, two additional command line arguments are needed:
* `-port` - port, through which the web client will be served
* `-selfies` - path to the folder, where selfies (helicopter shots) will be saved

For example:
`./WebService.exe -port 8080 -selfies C:\Work\Therapyu\vr-inner-child-unity\selfies\`

⚠️ If path contains spaces, wrap it with quotation marks

⚠️ If you run the web client development server (`npm run dev`), it will probably occupy port `8080`. In that case, change the port to something else

