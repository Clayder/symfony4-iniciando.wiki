Para criar uma rota, é só acessar _config/routes.yaml_  e realizar a configuração: 

    hello_world:
        patth: /hello-world
        controller: App\Controller\HelloController::world

Quando acessarmos  http://127.0.0.1:8000/hello-world o Symfony vai reconhece o controlador. 

A outra forma de criar rotas é utilizando o componente **annotations** , dessa forma não é mais necessário utilizar o arquivo routes.yaml, toda a configuração das rotas  vai ser no controller. 

**Instalação:** `composer require annotations`

Exemplo:  Controller *HelloController.php*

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

Para definir a rota, precisamos apenas utilizar a notação _@Route_. 