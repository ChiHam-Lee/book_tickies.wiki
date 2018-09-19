
                目录

一丶  项目简介
二丶  项目目的
三丶  实现环境
四丶  系统需求分析与详细设计
      4.1 总体需求分析
      4.2 各功能模块需求分析
五丶  具体内容
     5.1  选座模块
      5.2 支付模块
      5.3 购票成功
      5.4 查看购票信息
    
六丶  运行过程
七丶  心得体会





一丶实验简介：   
二丶实验目的：
设计一个基于微信公众号的在线抢票系统，实现在线选座和购票等功能，此次课程设计是软件工程相关专业的一个综合性实践教学环节，是学习完《软件设计与体系结构》课程后进行的一次全面的综合练习。其目的在于促进学生复习和巩固软件工程以及软件设计与软件体系结构的相关思想、理论与方法，并能运用所学知识，通过本课程设计让学生进行系统开发，提高学生对于软件设计与体系结构的理解。本课程设计要求学生基于最流行的编程语言，了解前后端协同开发，了解后端系统架构，掌握软件测试的技巧，熟练掌握团队开发技能，期望能为学生走上社会奠定较好的应用开发基础。 

三丶实验环境：
1.	myeclipse8.5
2.	Mysql5.7  
3.	谷歌浏览器
4.	Natapp内网穿透工具
四丶系统需求分析与详细设计：

  4.1  总体需求分析
微信抢票系统是在线选座和抢票的系统，其主要功能包括用户从公众号进入选座界面，查看当前影片座位情况，选座，确认支付完成购票，以及查看购票信息。

4.2  各功能模块需求分析
功能部分有购票大厅、在线选票、在线支付，购票历史，生成订单信息等几部分组成。
模块功能介绍：
购票大厅：用于展示商品信息，用户可通过此页面进行电影票订购。
在线选座：此部分显示座位分布情况，用户可在此界面选择座位。
在线支付：用户可在此界面对订单进行支付。
购票历史：用户可在此界面查看购票记录。
生成订单信息：用户生成购票订单信息。





4.3 数据库设计
4.3.1 座位信息表：包括座位号，情况，取票号，id为座位号。
 

 4.3.2 购票信息信息表：包括电影名，座位号，时间，取票号，座位号为主键。 
 



五丶实验内容:
  5.1选座模块：            
              //判断页面加载完成
    window.onload = function () {
        if (document.readyState == "complete") {
            $("body").show();
        }};
    var arr = []; //已选座位数组
    var dj = 30; //电影票单价 number
    var xxx=new Array();
    var yyy=new Array();
    var ij=0;
    var ji=0;  
    $(".danjia").text(dj);
    /*遍历检查售票状态
     typ ==0 可选 typ ==1 已选 typ ==2 已售  */
    $(".content li").each(function (index) {
        var typ = $(".content li").eq(index).attr("typ");
        if (typ == "2") {
            $(".content li").eq(index).css("background", "#000000");
        }
    });
    //已选座位添加
    function add(msg) {
        var html = '<div>' + msg + '</div>';
        return html;
    }
    //选座点击事件
    function check(dom) {    
        var txt = $(dom).parent().parent().attr('pai') + "排" + parseInt($(dom).index() + 1) + "座";
        var typ = $(dom).attr("typ");
        if (typ == "0") {
            if (arr.length > 0) {
                alert("一人只能选择1个座位！");
                return false;
            } else {     
                $(dom).css("background", "#778899");
                $(dom).attr("typ", "1");
                arr.push(txt);
                $(".yxz").append(add(txt));
                $(".num").text(arr.length);//已选电影票数量
                $(".rmb span").text(dj * arr.length);//已选电影票总价
                 xxx[0]=$(dom).parent().parent().attr('pai');
                yyy[0]=parseInt($(dom).index() + 1);
            }   
        } else if (typ == "2") {
            alert("该座位已售出！");
            return false;
        } else {
            $(dom).css("background", "#f5f5f5");
            $(dom).attr("typ", "0");
            var index = arr.indexOf(txt);
            arr.removeByValue(txt);//指定数组删除
            $(".yxz div").eq(index).remove();
            $(".num").text(arr.length);//已选电影票数量
            $(".rmb span").text(dj * arr.length);//已选电影票总价    
        }    
    }  
    //数组删除指定元素方法
    Array.prototype.removeByValue = function (val) {
        for (var i = 0; i < this.length; i++) {
            if (this[i] == val) {
                this.splice(i, 1);
                break;   }
        }
      }  
     function buyseat(){
       window.location.href="buy.jsp?xxx=" + xxx + "&yyy=" + yyy;
       //alert(xxx[0]);
      }
            
   5.2 支付模块
String x= request.getParameter("xxx"); 
        String y= request.getParameter("yyy");
        String[] xx = x.split(",");
        String[] yy = y.split(",");
        String[] number={""};
      for(int j=0;j<xx.length;j++){
       number[j]=xx[j]+yy[j];
        }   
        session.setAttribute("number", number);
    	 out.print("已选择座位:");
    	 for(int i=0;i<xx.length;i++){
    	 out.println(xx[i]+"排"+yy[i]+"座"+"\n"+"           ");  
    	 out.print("|");
    	 }
   	  判断抢票是否成功：  
String ty=""; 
     Class.forName("com.mysql.jdbc.Driver").newInstance();
     Connection conn=java.sql.DriverManager.getConnection
     ("jdbc:mysql://localhost:3306/movie","root","123456");     
     sqll=conn.prepareStatement("select * from seat where number =?");
     sqll.setString(1,number[0]);
     rs =sqll.executeQuery();            
          while(rs.next()){
          ty=rs.getString("type");  
               if(ty.equals("2")){
           response.sendRedirect("001.jsp");   }    
           else{
           response.sendRedirect("updb.jsp");
           }        }
     rs.close();
     sqll.close();
     conn.close();
     
5.3  购票成功：
Class.forName("com.mysql.jdbc.Driver").newInstance(); 
Connection con= java.sql.DriverManager.getConnection("jdbc:mysql://localhost:3306/movie","root","123456");                      
    Statement stmt=con.createStatement();
    int col=stmt.executeUpdate("update seat set type='2' where number="+number[0]);
    stmt.close();
    con.close();              
          

5.4 查看购票信息：         
      String ty=""; 
     Class.forName("com.mysql.jdbc.Driver").newInstance();
     Connection conn=java.sql.DriverManager.getConnection
     ("jdbc:mysql://localhost:3306/movie","root","123456");     
     sqll=conn.prepareStatement("select * from movie where number =?");
    sqll.setString(1,number[0]);
    rs =sqll.executeQuery();             
          while(rs.next()){
          ty=rs.getString("id");
          number[0]= rs.getString("number");         
       out.println("<font color=\"red\" size=\"18\" face=\"Arial\">电       影    ：《superman》 </font>"+"<br>");
       out.println("<font color=\"red\" size=\"18\" face=\"Arial\">座       位    ："+number[0]+"号</font>"+"<br>");
       out.println("<font color=\"red\" size=\"18\" face=\"Arial\">时       间    ：2018/09/10/19：00</font>"+"<br>");
       out.println("<font color=\"red\" size=\"18\" face=\"Arial\">取票号 :"+ty+"</font>");              
     }    
     rs.close();
     sqll.close();
     conn.close();



六丶 运行过程
   打开natapp和谷歌浏览器，进入微信公众号
 
点击进入在线抢票。
 
   选座之后点击购票，进入支付界面。
 

购票失败（支付过程中被别人抢先购票）会跳转回选座界面，成功则跳到购票信息界面。
 
 点击返回选座界面，可看到选择座位已变化。
 
七丶心得体会










