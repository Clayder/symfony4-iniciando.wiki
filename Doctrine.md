

# Comandos

**Instalando:** `composer req doctrine maker`

**Criando entidades:** `php bin/console make:entity Produto`

**Migrations:**
*     php bin/console doctrine:migrations:diff
	* Cria um arquivo de migração 

*     php bin/console doctrine:migrations:migrate
	* Cria as tabelas no banco de dados.

Para realizar alguma ação com o banco de dados (ex: CRUD), temo que utilizar o método **getManager**

    $em = $this->getDoctrine()->getManager();

## Exemplos

1) Listando produtos

       <?php  
      
       namespace App\Controller;  
      
       use App\Entity\Produto;  
       use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;  
       use Symfony\Component\Routing\Annotation\Route;  
      
       class ProdutoController extends AbstractController  
       {  
         /**  
          * @Route("/produto", name="produto")  
          */  
          public function index()  
          {  
             $em = $this->getDoctrine()->getManager();  
             $produtos = $em->getRepository(Produto::class)->findAll();  
             return $this->render('produto/index.html.twig', [  
                 'controller_name' => 'ProdutoController',  
                 'produtos' => $produtos  
             ]);  
           }
       }
