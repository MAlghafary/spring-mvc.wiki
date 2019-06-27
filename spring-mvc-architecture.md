###  Request Life Cycle 
  - DispatcherServlet : the fornt-controller in spring MVC 
  - DS will forward to one or more handler-mappings, to get back the controller
  - DS sends the request to the controller 
  - Request processed by the controller, in traditional web apps, the controller will include a logical view name in the 
    result it produces
  - DS talks to the view-resolver(one or more) to resolve the logical view name to an actual View(in case of traditional web 
    apps only, in REST Apis, the return value from the handler method will be converted to an HttpResponse) 
  - DS forwards the request to the view including the model,view will use the model to render and send to client via the 
    response object. 
   
    