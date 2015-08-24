Для того, чтобы начать знакомство с игровым движком первоначально рекомендуется просмотреть примеры из папки "Demo".

Ниже представлен минимальный игровой код:

          <!DOCTYPE html>
          <html> 
           <head>
            <script type="text/javascript" src="j2ds/math.js"></script>
            <script type="text/javascript" src="j2ds/input.js"></script>   
            <script type="text/javascript" src="j2ds/dom.js"></script>
            <script type="text/javascript" src="j2ds/j2ds.js"></script>
            <script type="text/javascript" src="j2ds/net.js"></script>
            <script type="text/javascript" src="j2ds/particles.js"></script>
            <script type="text/javascript" src="j2ds/post.js"></script>  
            <meta http-equiv="content-type" content="text/html; charset=UTF-8" />
            <meta name="viewport" content="width=device-width,user-scalable=no" />  
            <title>BezaBead</title>
           </head>

          <body id="gameBody">
           <canvas id="iCanvas" width="550" height="300"></canvas>
          <div id="hint"></div>

          <script type="text/javascript">

          initInput('gameBody');

          scene= createScene('iCanvas', '#C6E9DD');

          post= createPost(scene);

          a= createRect(vec2df(50, 50), vec2df(30, 30), 'black');

          function Game() {

           a.turn(10);

           a.draw(scene);

           scene.drawText(vec2df(10, 5), 'Hello, World!'; 
           
           post.motionBlur(10);
           
          }  

          startGame(GameNew, 30);
          </script>

          </body>
          </html>


Используя код, написанный выше, вы можете начать разрабатывать вашу HTML5 игру.