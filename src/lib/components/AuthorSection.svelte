<script>
    import authorPic from "$assets/profile-pic.jpg"
</script>

<section class="landing-page-section">
    <h2 class="mb-l">About the author</h2>
    <div class="author-container">
        <div class="author-text">
            <p>
                Lorem ipsum dolor sit amet consectetur adipisicing elit. Explicabo doloribus voluptatum, consequuntur maxime reiciendis eveniet fugit tempora, quo at ratione quaerat earum sit et aut, ipsum itaque quidem impedit fugiat commodi vitae illo quod iure culpa? Nihil dolore voluptatibus velit expedita iure culpa accusamus, possimus mollitia eius odio dolores nesciunt quos esse repellendus consectetur porro excepturi vitae provident repellat adipisci?
            </p>

            <p>
                Lorem ipsum dolor sit amet consectetur adipisicing elit. Explicabo doloribus voluptatum, consequuntur maxime reiciendis eveniet fugit tempora, quo at ratione quaerat earum sit et aut, ipsum itaque quidem impedit fugiat commodi vitae illo quod iure culpa? Nihil dolore voluptatibus velit expedita iure culpa accusamus, possimus mollitia eius odio dolores nesciunt quos esse repellendus consectetur porro excepturi vitae provident repellat adipisci?
            </p>
        </div>
        <img src={authorPic} alt="Author Àlex Cuadrado Masó">
    </div>
</section>

<style>
    .author-container{
        display: flex;
        justify-content: space-between;
    }

    .author-container img{
        width: 40%;
        border: 6px solid black;
        box-shadow: 0 4px 24px rgba(0, 0, 0, 0.5);
    }

    .author-text{
        width: 55%;
    }
</style>