<!DOCTYPE HTML>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Locadora</title>
<link rel="stylesheet" type="text/css" href="https://github.com/MM1978/mm1978.projeto.locadora/wiki/frontEnd.css" >
<script type="application/javascript">
function menu(){	
	var x = document.getElementById("menu").style.display;
	if(x == '' || x =='none' ){
	document.getElementById("menu").style.display = "block";
	}
	if(x == 'block'){
	document.getElementById("menu").style.display = "none";
	}
}
</script>
</head>

<body>
	<!--Header-->
	<div class="headerAll">
    	<div class="header">
        	<div class="headerLine">
                <div class="headerLogo">
                    <img src="img/topo.PNG" alt="" title="" />
                </div>
                <div class="headerForm">
                    <form method="post" action="">
                        <input type="text" name="busca" />
                    </form>
                <div class="clearBoth"></div>
                </div>
                <div class="headerSocial">
                    <img src="img/mail.PNG" alt="" title="" />
                    <img src="img/face.PNG" alt="" title="" />
                    <img src="img/home.PNG" alt="" title="" />
                </div>
            </div>
        </div>
    </div>
    <div class="clearBoth"></div>
    <!--Nav-->
    <div class="navAll">
    	<div class="nav">
        	<div class="menu">
            	<img src="img/menu.png" alt="" title="" onClick="menu()" />
            	<ul id="menu" >
                	<a href="" style="text-decoration:none; color:#FFF"><li>Ação</li></a>
                    <a href="" style="text-decoration:none;color:#FFF""><li>Animação</li></a>
                    <a href="" style="text-decoration:none;color:#FFF""><li>Aventura</li></a>
                    <a href="" style="text-decoration:none;color:#FFF""><li>Comédia</li></a>
                    <a href="" style="text-decoration:none;color:#FFF""><li id="ocultar">Comédia Romantica</li></a>
                    <a href="" style="text-decoration:none;color:#FFF""><li id="ocultar1">Documentário</li></a>
                    <a href="" style="text-decoration:none;color:#FFF""><li>Drama</li></a>
                    <a href="" style="text-decoration:none;color:#FFF""><li id="ocultar2">Fantasia</li></a>
                    <a href="" style="text-decoration:none;color:#FFF""><li id="ocultar3">Faroeste</li></a>
                    <a href="" style="text-decoration:none;color:#FFF""><li>Ficção</li></a>
                    <a href="" style="text-decoration:none;color:#FFF""><li>Guerra</li></a>
                    <a href="" style="text-decoration:none;color:#FFF""><li>Lançamentos</li></a>
                </ul>
            </div>
        </div>
    </div>
    <div class="clearBoth"></div>
    <!--Content-->
    <div class="contentAll">
    	<div class="content">
        	<div class="boxLarge" id="boxLarge">
            	<div class="boxLargeLine">
                	<h3>Ultimos Lancamentos</h3>
                </div>
             
                <div class="boxLargeLine">
                	<div class="boxLargeImg">
                    	<div class="boxLargeImgLine"><img src="http://www.filmesonlinegratis.com/wp-content/uploads/2018/02/338970-214x300.jpg" alt="" title=""></div>
                        <div class="boxLargeImgLine">
                        	<h4><a href="">Tomb Raider</a></h4>
                        </div>
                    </div>  
                    <div class="boxLargeImg">
                    	<div class="boxLargeImgLine"><img src="http://www.filmesonlinegratis.com/wp-content/uploads/2018/02/338970-214x300.jpg" alt="" title=""></div>
                        <div class="boxLargeImgLine">
                        	<h4><a href="">Tomb Raider</a></h4>
                        </div>
                    </div>
                    <div class="boxLargeImg" >
                    	<div class="boxLargeImgLine"><img src="http://www.filmesonlinegratis.com/wp-content/uploads/2018/02/338970-214x300.jpg" alt="" title=""></div>
                        <div class="boxLargeImgLine">
                        	<h4><a href="">Tomb Raider</a></h4>
                        </div>
                    </div>
                    <div class="boxLargeImg" >
                    	<div class="boxLargeImgLine"><img src="http://www.filmesonlinegratis.com/wp-content/uploads/2018/02/338970-214x300.jpg" alt="" title=""></div>
                        <div class="boxLargeImgLine">
                        	<h4><a href="">Tomb Raider</a></h4>
                        </div>
                    </div>
                    <div class="boxLargeImg" >
                    	<div class="boxLargeImgLine"><img src="http://www.filmesonlinegratis.com/wp-content/uploads/2018/02/338970-214x300.jpg" alt="" title=""></div>
                        <div class="boxLargeImgLine">
                        	<h4><a href="">Tomb Raider</a></h4>
                        </div>
                    </div>
                    <div class="boxLargeImg" >
                    	<div class="boxLargeImgLine"><img src="http://www.filmesonlinegratis.com/wp-content/uploads/2018/02/338970-214x300.jpg" alt="" title=""></div>
                        <div class="boxLargeImgLine">
                        	<h4><a href="">Tomb Raider</a></h4>
                        </div>
                    </div> 
                    <div class="boxLargeImg" >
                    	<div class="boxLargeImgLine"><img src="http://www.filmesonlinegratis.com/wp-content/uploads/2018/02/338970-214x300.jpg" alt="" title=""></div>
                        <div class="boxLargeImgLine">
                        	<h4><a href="">Tomb Raider</a></h4>
                        </div>
                    </div>                                
                
                </div>
                
                
        </div>
    </div>
</body>
</html>