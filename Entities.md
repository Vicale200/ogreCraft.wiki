# Entity Types

## Alphas

Alphas appear just one on every village and they love be sitting in their thrones. This mob has 4 phases based on his health and he has some special attacks. You can interact them and ask for missions or just talk with them.
        
Their models are based on the common ogres but I made them more intimidating with horns in their chests and bigger horns in their heads. Also I thought that a cape makes their animations more interesting. One detail that I don't use for the moment is the tiny chest they have in their hips, but for a future it will be used for make some special attacks or a method of obtain items from alphas. Something about animations is that geckolib provides a lot of useful things so I thought that this library is needed for the complex activities alphas have.
    
They have 4 phases based on their health, this is represented in their abstract alpha class and used for attack caracteristics or boss bars.       
          
     public int getPhaseID() {
             if (this.getHealth() > 300D && this.getHealth() < 400D) {
                 return 1;
             } else if (this.getHealth() > 120D && this.getHealth() <= 300) {
                 return 2;
             } else if (this.getHealth() <= 120D) {
                 return 3;
             } else {
                 return 0;
             }
         }


### Over Alpha Ogre

This ogre will be sitting on the center of villages. He has a darker skin than the common ogres and he wears some gold bracelets, also he is taller than the other ogres.  
     
![image](https://user-images.githubusercontent.com/101032481/225186131-8f97faff-af6d-49a8-b220-87f5aa9f70de.png)
              
### Cave Alpha Ogre

This ogre will be sitting at the center of cave villages. His skin has 2 groups of glowing dots instead of 1, these dots will flash separately from time to time. He wears some diamond bracelets and he is also taller than the other ogres.

![image](https://user-images.githubusercontent.com/101032481/225186885-a89603a4-83eb-43cc-9c37-a1ab93d75619.png)
        
## Common Ogres

### Over Ogre

### Cave Ogre

## Warriors

### Warrior Over Ogre

### Warrior Cave Ogre

## Special Ogres

### Ice Ogre

## Warthogs

### Mutated warthog

### Cavern Warthog