# Zener Engine Tutorial

## Create a Simple Scene

If you want to create a new game, you should create a game class extending the `BasicGame` class and override init method to initialize your game.

In the init method, you should create a world, which is a basic "container" to place your entities and run a bunch of systems. (Please have some basic Entity Component System knowledge before reading this guide) and then add some systems needed to world.

    @Override
    protected void init() {

        // create new world
        world = new World();

        // put the world in your game
        setWorld(world, "gameWorld");

        // add systems to the world

        // AttachSystem handles the relative transform of the entities
        world.setSystem(new AttachSystem());
        // GLRenderSystem renders visible Entity in modern OpenGL context
        world.setSystem(new GLRenderSystem(world));

        // initialize the world after you added the systems
        world.initialize();

The next step is adding entities to your world

        // add notorious suzanne model entity
        model = world.createEntity();
        model.addComponent(new GeometryComponent(new ModelGeometry("suzanne", resourceManager.getModel("suzanne").getMesh()), false));
        model.addComponent(new MaterialComponent(new NormalMaterial(resourceManager.getModel("suzanne").getMaterial()), false));
        model.addComponent(new TransformComponent(new Transform(0, 0, 0)));
        world.addEntity(model);

        // add camera entity
        cam = world.createEntity();
        cam.addComponent(new ViewComponent(new PerspectiveProjection()));
        Transform camTransform = new Transform(0, -3, 0);
        camTransform.getRotation().lookAt(new Vector3f(0, 3, 0), new Vector3f(0, 0, 3));
        cam.addComponent(new TransformComponent(camTransform));
        world.addEntity(cam);

        // add first light entity
        LightComponent lc1 = new LightComponent();
        lc1.setDiffuse(new Vector3f(0.8f, 0.8f, 0.8f));
        light1 = world.createEntity();
        light1.addComponent(lc1);
        light1.addComponent(new TransformComponent(new Transform()));
        world.addEntity(light1);

Wow, you have finished the most important part of your simple game without writing a update loop that is normal in other game engine.

Finally, What you need to do is wrapping your game in a appropriate game container to finish your main method.

    public static void main(String[] args) throws ZenerException {
        MyGame game = new MyGame();
        AppGameContainer container = new AppGameContainer(game);
        container.setDisplayMode(800, 600, false);
        container.setAlwaysRender(true);
        container.setTargetFrameRate(60);
        container.start();
    }

Run your application, the famouse suzanne model will be presented on your screen.
