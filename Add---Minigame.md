# How to add new Minigames

Adding a new Minigame is simple. To create and add a new Minigame you must create a Minigame class and register it in the GameEngine.

## Minigame class
Create a Class it must extend `Fragment` and implement the `MiniGame` interface.

For the minigame to communicate with the Engine and GameActivity you must implement the setGameListener like:

```java
    @Override
    public void setGameListener(GameListener listener) {
        this.listener = listener;
    }
```

To access views like in an Activity you must use the findViewById in the onViewCreated like:

```java
    @Override
    public void onViewCreated(@NonNull View view, Bundle savedInstanceState) {
		Button btn = (Button) getView().findViewById(R.id.button_1);
	}
```

To see an example on how to create a Minigame see [ColorButtonMinigame](https://github.com/Scodun/Bop-It/blob/9617242734cd6814435ebbaf347a7bac389e55b0/app/src/main/java/com/se2/bopit/domain/games/ColorButtonMinigame.java "ColorButtonMinigame").

## Register Minigame
After creating the Minigame Class. You must add it to the minigame Array in the GameEngine Class. 
```java
        miniGames = new ArrayList<>(
                Arrays.asList(
                        ColorButtonMinigame.class,
						//Add new class here
                )
        );
```