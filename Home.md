Welcome to the UltimateApp wiki!

# Application initial specifications

## User experience
- The user enters the app through the home page (screen 1)
- When the user selects 'Fitness' or 'Frisbee' on homepage (screen 1), he is redirected to the 'Fitness/frisbee' drills (screen 2) page (only drills from relevant type are displayed)
  - From a drills list page (screen2), he can select a specific drill and be redirected to the relevant drill presentation page (screen 3) where he can access a description and a video/animation specific to the drill (screen 6)
  - He can also use filters to see specific drills on the drill list page (screen 4)
- When the user selects 'Training', he is redirected to the list of training sessions, that can be filtered
  - When selecting a training, the user is presented the content of this training after a short description (not specified yet, see screen 5)

## Vocabulary (= data structures)

- A **drill** : is an exercise. It can contain **steps**. Eg. a fitness drill could be "Upper body strength" with several steps : "10 push ups", "1 min plank" and "10 pull ups".
- A **training** gathers several drills that have a common objective. It may be applied directly by a coach as a session for his team


```graphql
App{
    drills: Drill[]
    programs: Programs[]
}
Program{
    title, picture, ...
    trainings: Training[]
}
Training{
    title, description, ...
    drills: Drill[]
}
Drill{
    title, picture, equipment, ...
    type: Fitness | Frisbee
    steps: Step[]
}
Step{
    illustrationType: 'youtube' | 'vimeo' | 'animation'
    source: string | complex animation object
    title, description
}

```


## Wireframes

![image](https://user-images.githubusercontent.com/3810795/77257176-fd4d6200-6c72-11ea-907c-3aee8b890e71.png)

![image](https://user-images.githubusercontent.com/3810795/77257225-44d3ee00-6c73-11ea-8213-2bb5fa411f0b.png)

![page4 (1)](https://user-images.githubusercontent.com/56125567/77332917-f8e08200-6d22-11ea-81b1-d37ae34c5bcd.PNG)
