# The Components
Components are the basic behaviors of an entity. They define how the entity interacts with the world and the user.  
Entities are containers for a collection of components. When an entity acquires a component,  a unique handler for that component is handed back to the entity and made available to you.  

Each component is its own little behavior engine. Let's take a run through the `velocity` component to get a better idea of what's happening inside. If you don't care how it works, you can skip this part.

1. The entity requests the velocity component
2. The request goes to the ECS Core which delegates all interactions between the maze of moving parts
3. The Core sends a message to the velocity component along with the entity's ID
4. Velocity component gets the message and creates a new handler object
5. Velocity then adds this handler to the entity's namespace, making it available to the entity script
6. The entity now has its very own velocity handler through which we can make changes to the behavior
7. The game logic updates, and the entity is automatically updated with the parameters of the velocity component

Each component has a set of methods through which to change the entity behavior