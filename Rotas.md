Para criar uma rota, acessar _config/routes.yaml_  e realizar a configuração: 

    hello_world:
        patth: /hello-world
        controller: App\Controller\HelloController::world

Dessa forma é só acessar: http://127.0.0.1:8000/hello-world que o Symfony reconhece o controlador. 

A outra forma de criar rotas é utilizando o componente **annotations** , dessa forma não é mais necessário utilizar o arquivo routes.yaml, toda a configuração das rotas vão ficar no controller. 

**Instalação:** `composer require annotations`

Exemplo:  Temos o controlador :

    <?php  
    use Symfony\Component\HttpFoundation\Response;  
    use Symfony\Component\Routing\Annotation\Route;  
      
    class HelloController  
    {  
	     /**  
	     * @return Response  
	     * @Route("hello-world")  
	     */  
	     public function world()  
	     {  
	         return new Response(  
	             "<html> Olá 2 </html>"  
	         );  
	     }
     }

Para definir a rota, precisamos apenas utilizar a notação @Route. 