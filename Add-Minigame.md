# How to add new Minigames

Adding a new Minigame is simple. To create and add a new Minigame you must create a Minigame class and register it in the `MiniGamesRegistry`.

## Button Based Minigame class
Create a class that extends `ButtonMiniGameFragment` and provide target model in super constructor call, e.g.:
```java
public class SimpleTextButtonMiniGame extends ButtonMiniGameFragment {

    private static final ArrayList<ButtonModel> possibleAnswers = initializeButtonModels();

    private static int numberAnswers = 3;

    public SimpleTextButtonMiniGame() {
        super(ButtonMiniGameModel.createRandomGameModel(possibleAnswers, numberAnswers));
    }

    private static ArrayList<ButtonModel> initializeButtonModels() {
        ArrayList<ButtonModel> buttonModelsTmp = new ArrayList<>();
        buttonModelsTmp.add(new ButtonModel("BOP"));
        buttonModelsTmp.add(new ButtonModel("NOP"));
        buttonModelsTmp.add(new ButtonModel("OOP"));
        buttonModelsTmp.add(new ButtonModel("HOP"));
        buttonModelsTmp.add(new ButtonModel("MOP"));
        return buttonModelsTmp;
    }
}
```


## General Minigame class
Create a Class. It must extend `Fragment` and implement the `MiniGame` interface.

For the minigame to communicate with the Engine and GameActivity you must implement the setGameListener:

```java
    @Override
    public void setGameListener(GameListener listener) {
        this.listener = listener;
    }
```

To access views like in an Activity you must use the findViewById in the onViewCreated:

```java
    @Override
    public void onViewCreated(@NonNull View view, Bundle savedInstanceState) {
		Button btn = (Button) getView().findViewById(R.id.button_1);
	}
```

To see an example on how to create a Minigame see [ColorButtonMinigame](https://github.com/Scodun/Bop-It/blob/9617242734cd6814435ebbaf347a7bac389e55b0/app/src/main/java/com/se2/bopit/domain/games/ColorButtonMinigame.java "ColorButtonMinigame").

## Register Minigame
After creating the Minigame Class. You must add it to the minigame Array in the MiniGameRegistry Class. 
```java
    static final Class<?>[] GAME_TYPES = {
            // add new class here, no matter in which order 
            ColorButtonMiniGame.class,
            SimpleTextButtonMiniGame.class,
            WeirdTextButtonMiniGame.class,
            ImageButtonMinigame.class,
            RightButtonCombination.class,
            ShakePhoneMinigame.class,
            PlacePhoneMiniGame.class
    };

```

## MiniGameType annotation
You can customize your Minigame default rules using annotation MiniGameType
e.g.
```java
@MiniGameType(name = "Weird Texts", enableByDefault = false)
public class WeirdTextButtonMiniGame extends ButtonMiniGameFragment {
```