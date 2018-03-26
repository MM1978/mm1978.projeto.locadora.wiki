.clearBoth{clear:both;}
body{background-color:#efefef; margin:0; padding:0;}

.headerAll{ margin:0; padding:0;}
.header{width:1200px;   margin: auto; }
.headerLine{width:100%; min-height:80px; }
.headerLogo{width:400px; padding-top:10px;  float:left; height:70px;}
.headerForm{width:650px;  float:left; height:80px; }
.headerForm form{ margin-top:25px;}
.headerForm input{width: 300px;  float:right; line-height:25px; margin-right:50px; }
.headerSocial{width:150px;  padding-top:10px;  float:left; height:70px;}
.headerSocial img {float:right; margin-right:5px;}

.navAll{ margin:0; padding:0;}
.nav{width:1200px;   margin: auto;   }
.menu{width:100%; height:40px; }
.menu ul{  margin:0; padding:0; background:#F00; color:#FFF; font-size:18px;}
.menu ul li{text-decoration:none;padding:10px 10px; line-height:40px; width: 100px; list-style:none; display:inline; }
.menu ul li:hover{background:#FFF; color:#F00; border-bottom:2px solid #F00;}
.menu ul li a{}
.menu img{display:none;}
#ocultar,#ocultar1,#ocultar2,#ocultar3{display:inline;}

.contentAll{min-height:20px; background:orange;}
.content{width:1200px; min-height:450px; margin: auto;  background:white; border-top:1px solid #FFF;  }

#boxLarge{width:1180px; min-height:250px;  }
.boxLarge{width:1180px; min-height:250px; margin:3px auto;  border-top:1px solid #CCC;  }
.boxLargeLine{width:100%; min-height:20px; margin-top:10px;   }
.boxLargeLine h3{margin:0; padding:0; color:#999; }
.boxLargeImg{width:130px; height:205px; margin:0 17px; border:#666 1px solid; float:left; }
.boxLargeImgLine{width:100%;}
.boxLargeImgLine img{width:130px; height:172px; border:0;}
.boxLargeImgLine h4{margin:0; padding:0;  text-align:center;}
.boxLargeImgLine a{text-decoration:none; color:#999;}
.boxLargeImgLine a:hover{text-decoration:underline;}
#ocultarBox, #ocultarBox1, #ocultarBox4, #ocultarBox5{display:;}

.footerAll{min-height:20px; background:orange;}
.footer{width:1200px; min-height:20px; background:silver;}


@media (min-width : 980px) and (max-width : 1200px) {
body{background:#666;}
.header, .nav, .content{width:980px;}
.headerLogo{width:450px;}
.headerLogo img{margin-left:30px;}
.headerForm{width:380px;}
.headerForm input{width: 270px; margin-right:50px;}
.headerSocial{width:150px;}
#ocultar, #ocultar1{display:none}
.menu ul li{padding:10px 15px;}
.boxLarge{width:1180px; overflow:scroll;}
.boxLargeImg{margin:0 15px;}
}

@media  (min-width : 768px) and (max-width : 979px) {
body{background:silver;}
.header, .nav,.content{width:768px;}
.headerLogo{width:100%;}
.headerLogo img{margin-left:200px;}
.headerForm{width:475px;}
.headerSocial{width:290px;}
.headerForm input{width: 370px;}
#ocultar,#ocultar1,#ocultar2{display:none;}
.menu ul li{padding:10px 10px;}
.boxLarge{width:768px;}
.boxLargeImg{margin:0 10px;}
}

@media (min-width : 480px) and (max-width : 767px) {
body{background:ccc;}
.header, .nav,.content{width:480px;}
.headerLogo{width:100%;}
.headerLogo img{margin-left:50px;}
.headerForm{width:100%;}
.headerForm input{width: 370px; float:left; margin-left:50px;}
.headerSocial{display:none;}
.menu img{display:block;}
#menu{display:none;}
.menu ul{ max-width:150px; }
.boxLarge{width:480px;}
.boxLargeImg{margin:0 0 10px 21px;}
}

@media (min-width : 320px) and (max-width : 479px) {
body{background:red;}
.headerLine{width:100%; }
.header, .nav,.content{width:320px; }
.headerLogo{width:100%;}
.headerLogo img{ width:330px; margin-left:15px;}
.headerForm{width:100%; }
.headerForm input{width: 330px; float:left; margin-left:5px;}
.headerSocial{display:none;}
.menu img{display:block;}
#menu{display:none;}
.menu ul{ max-width:150px; }
.boxLarge{width:320px;}
.boxLargeImg{margin:0 0 10px 18px;}

}

@media (min-width : 280px) and (max-width : 319px) {
body{background:blue;}

}
