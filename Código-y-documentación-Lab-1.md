### Robot world:


import greenfoot.*;  // (World, Actor, GreenfootImage, Greenfoot and MouseInfo)

/**
 * Creación de los elementos en el mundo.
 * 
 * @author Daniel Barco López
 * @version 0.1 (31/01/2021)
 */
public class RobotWorld extends World

{

    /**
     * Constructor for objects of class RobotWorld.
     * 
     */
    public RobotWorld()
    {    
        // Create a new world with 600x400 cells with a cell size of 1x1 pixels.
        super(800, 600, 1); 
        
        prepareScenario();
    }
    /*
     * Esta sub clase añade los objetos físicos mediante coordenadas
     * 
     */
    public void prepareScenario()
    {
       addObject (new Robot(),48,50);
        
        int walls[][]=new int [800][600];
        for (int i=0;i<=2;i++)
        {
            addObject(new Wall(),52+107*i,147);
        }
        for (int a=0;a<=2;a++)
        {
            addObject(new Wall(),587+107*a,147);
        }
        addObject (new Wall(),52,147);
        addObject (new Wall(),159,147);
        addObject (new Wall(),266,147);
        addObject (new Wall(),587,147);
        addObject (new Wall(),692,147);
        addObject (new Wall(),791,147);
        addObject (new Block(),427,145);
        addObject (new Home(),751,552);
        addObject (new ScorePanel(),71,554);
        addObject (new Pizza(),720,46);
        addObject (new Pizza(),433,38);
        addObject (new Pizza(),183,302);
        addObject (new Pizza(),682,312);
        addObject (new Pizza(),417,537); 
    }
}

***

### Block:


import greenfoot.*;  // (World, Actor, GreenfootImage, Greenfoot and MouseInfo)

/**
 * Bloqueo que rota a velicdad de 2, obstaculo para el jugador.
 * 
 * @author Daniel Barco López 
 * @version 0.1 (31/01/2021)
 */
public class Block extends Actor
{
    /**
     * Block, actua y se mueve a "2" de velocidad en las manecillas del reloj.
     */
    public void act() 
    {
        turn​(2);// Add your action code here.
    }    
}

***

### Home:


import greenfoot.*;  // (World, Actor, GreenfootImage, Greenfoot and MouseInfo)

/**
 * Casa, punto de control para el jugador.
 * 
 * @author Daniel Barco López 
 * @version 0.1 (31/01/2021)
 */
public class Home extends Actor
{
    /**
     * Home tendrá la funcion de ser la "salida del juego".
     */
    public void act() 
    {
        // Add your action code here.
    }    
}

***

### Pizza:


import greenfoot.*;  // (World, Actor, GreenfootImage, Greenfoot and MouseInfo)

/**
 * Son el oebjtivo y puntuación.
 * 
 * @author Daniel Barco López
 * @version 0.1 (31/01/2021)
 */
public class Pizza extends Actor
{
    /**
     * Tendra la funcion de aumentar el marcador.
     */
    public void act() 
    {
        // Add your action code here.
    }    
}

***

### Robot:


import greenfoot.*;  // (World, Actor, GreenfootImage, Greenfoot and MouseInfo)

/**
 * El robot, que es manejado por el jugador mediante el teclado.
 * 
 * @author Daniel Barco López
 * @version 0.1 (31/01/2021)
 */
public class Robot extends Actor
{
    /**
     * Este se mueve mediante las teclas de movimiento del teclado.
     */
    public void act() 
    {
        if(Greenfoot.isKeyDown("right"))
        {
            setLocation(getX() + 3, getY());
        }
        if(Greenfoot.isKeyDown("left"))
        {
            setLocation(getX() -3, getY());
        }
        if(Greenfoot.isKeyDown("down"))
        {
            setLocation(getX(), getY() + 3);
        }
        if(Greenfoot.isKeyDown("up"))
        {
            setLocation(getX(), getY() - 3);
        }
    }    
}

### Score Panel:


import greenfoot.*;  // (World, Actor, GreenfootImage, Greenfoot and MouseInfo)

/**
 * Define los puntos.
 * 
 * @author Daniel Barco López
 * @version 0.1 (31/01/2021)
 */
public class ScorePanel extends Actor
{
    /**
     * 
     */
    public void act() 
    {
        // Add your action code here.
    }    
}

***

### Wall:


import greenfoot.*;  // (World, Actor, GreenfootImage, Greenfoot and MouseInfo)

/**
 * Obstaculo para el jugador.
 * 
 * @author Daniel Barco López
 * @version 0.1 (31/01/2021)
 */
public class Wall extends Actor
{
    /**
     * 
     */
    public void act() 
    {
        // Add your action code here.
    }    
}
