# HTML-exercise
Taco shop

<!DOCTYPE html>
<htnml lang="en">

    <head>
        <meta charset="UTF-8">
        <meta name="author" content="<Murad Hosaain">
        <meta name="description" content="The Official Website for The Little Taco Shop">
        <title>The Little Taco Shop</title>
        <link rel="icon" href="🌮" type="image/x-icon">
        <link rel="stylesheet" href="css/style.css"> 
    </head>

     <body>
       <heder>
        <h1>Welcome to The Little Taco Shop</h1>
         <nav>
            <ul>
                <li> 
                    <a href="#about">About <abbr title="The Little Taco Shop">LTS</abbr></a>
                </li>
                <li> 
                    <a href="#menu">Menu</a>
                </li>
                <li> 
                    <a href="hours.html">Store Hours</a>
                </li>
                <li> 
                    <a href="contact.html">Contact us</a>
                </li>
            </ul>
         </nav>
           <figure>
            <img src="HTML & CSS EXERCISE\Freecodecamp Projects Image\tacos & drinks.webp" alt="tacos & drinks"
            title="We love tacos!" width="250" height="250">
              <figcaption>
                Tacos and a Drink.
              </figcaption>
           </figure>
             </heder>
            <hr>

            <main>
              <article id="about">
                <h2>About <abbr title="The little Taco Shop">LTS</abbr></h2>
                <p>
                    <abbr title="The little Taco Shop">LTS</abbr> was founded 
                    in <time datetime="2022">2022.</time> Our shop was bulit
                    from a <strong>love of tocas</strong> 🌮🌮🌮. We hope shop adds a unique and 
                    mouthwatering flavour of tacos food in our small town.
                </p>
                   <aside>
                    <h3>Taco Trivia</h3>
                    <details>
                        <summary>When did tacos first appear in the US?</summary>
                        <p>
                            Jeffery M. Pilcher, taco historian and professor of 
                            history at the university of Minnesota, says the earliest 
                            mention of tacos in the US are in newspaper from 
                            <time datetime="1905">1905</time>.
                        </p>
                    </details>
                   </aside>

              </article>
               <hr>
               <article id="menu">
                <h2>Our Menu</h2>
                 <table>
                    <caption>Our Tacos</caption>
                     <thead>
                        <tr>
                            <th>tacos</th>
                            <th scope="col"><abbr title="Quantity">Qty</abbr></th>
                            <th scope="col">Price</th>
                        </tr>
                     </thead>
                      <tbody>
                        <tr>
                            <th scope="row" rowspan="3">Crunchy</th>
                             <td>1</td>
                             <td>$1.50</td>
                        </tr>
                        <tr>
                             <td>2</td>
                             <td>$2.50</td> 
                        </tr>
                            <tr>
                                 <td>3</td>
                             <td>$3.25</td>
                            </tr>
                        <tr>
                            <th scope="row" rowspan="3">Soft</th>
                             <td>1</td>
                             <td>$2.00</td>
                        </tr>
                        <tr>
                             <td>2</td>
                             <td>$3.50</td> 
                        </tr>
                            <tr>
                                 <td>3</td>
                             <td>$4.50</td>
                            </tr>
                      </tbody>
                       <tfoot>
                        <tr>
                            <td colspan="3">
                             Chips &amp; Salsa $2.00
                             </td>
                        </tr>
                       </tfoot>
                 </table>
                  <br>
                    <p>
                        <a href="#">Back to Top</a>
                    </p>
               </article>
            </main>
        <footer>
            <p>Copyright &copy;The Little Taco Shop</p>
        </footer>
     </body>
</htnml>
