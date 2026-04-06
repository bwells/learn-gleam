# Day 7: Week 1 Exercise — Build a Card Game Data Model

## Putting It All Together

This exercise combines everything from Week 1: types, pattern matching,
functions, and pipes. You'll build a data model for a card game.

## The Challenge

Model a standard deck of playing cards and implement some basic operations.

### Step 1: Define the Types

```gleam
pub type Suit {
  Hearts
  Diamonds
  Clubs
  Spades
}

pub type Rank {
  Ace
  Two
  Three
  Four
  Five
  Six
  Seven
  Eight
  Nine
  Ten
  Jack
  Queen
  King
}

pub type Card {
  Card(rank: Rank, suit: Suit)
}

pub type Hand {
  Hand(cards: List(Card))
}
```

### Step 2: Implement These Functions

```gleam
import gleam/int
import gleam/io
import gleam/list
import gleam/string

/// Return the point value of a rank (Ace = 11, face cards = 10)
pub fn rank_value(rank: Rank) -> Int {
  todo
}

/// Return a display string like "Ace of Spades"
pub fn card_to_string(card: Card) -> String {
  todo
}

/// Calculate the total points in a hand
pub fn hand_value(hand: Hand) -> Int {
  todo
}

/// Return only cards of a given suit from a hand
pub fn cards_of_suit(hand: Hand, suit: Suit) -> List(Card) {
  todo
}

/// Return the highest-value card in a hand
/// Hint: What should this return for an empty hand? Think Option!
pub fn highest_card(hand: Hand) -> Result(Card, String) {
  todo
}

pub fn main() {
  let hand = Hand(cards: [
    Card(rank: Ace, suit: Spades),
    Card(rank: Ten, suit: Hearts),
    Card(rank: King, suit: Diamonds),
    Card(rank: Three, suit: Spades),
  ])

  // Print each card
  hand.cards
  |> list.map(card_to_string)
  |> list.each(io.println)

  // Print hand value
  io.println("Hand value: " <> int.to_string(hand_value(hand)))

  // Print spades
  io.println("\nSpades in hand:")
  hand
  |> cards_of_suit(Spades)
  |> list.map(card_to_string)
  |> list.each(io.println)
}
```

### Step 3: Bonus Challenges

1. **Implement `full_deck`**: Generate all 52 cards using `list.flat_map`
2. **Implement `shuffle`**: Look up `gleam/list` for a shuffle function
3. **Implement `deal`**: Take N cards from a deck and return `#(Hand, List(Card))`
   (the hand and the remaining deck) — this introduces **tuples**!

```gleam
pub fn deal(deck: List(Card), count: Int) -> #(Hand, List(Card)) {
  let hand_cards = list.take(deck, count)
  let remaining = list.drop(deck, count)
  #(Hand(cards: hand_cards), remaining)
}
```

Note: `#(a, b)` is Gleam's tuple syntax. Elm uses `(a, b)`.

## Solution Hints

<details>
<summary>Hint for rank_value</summary>

Use a big `case` expression. This is a great place to practice pattern matching
with all those variants!

```gleam
pub fn rank_value(rank: Rank) -> Int {
  case rank {
    Ace -> 11
    Two -> 2
    // ...
    Jack | Queen | King -> 10
  }
}
```

Note the `|` pattern to handle all face cards at once.
</details>

<details>
<summary>Hint for highest_card</summary>

```gleam
pub fn highest_card(hand: Hand) -> Result(Card, String) {
  hand.cards
  |> list.reduce(fn(best, card) {
    case rank_value(card.rank) > rank_value(best.rank) {
      True -> card
      False -> best
    }
  })
  |> result.replace_error("Empty hand")
}
```

`list.reduce` returns a `Result` because the list might be empty — just
like how you'd need to handle `Nothing` in Elm for `List.head`.
</details>

## Reflection

At the end of Week 1, notice how similar Gleam feels to Elm:
- Same functional style
- Same emphasis on types and pattern matching
- Same immutability
- Same "make impossible states impossible" philosophy

The main differences so far are **syntactic** (braces, snake_case, `fn`) and
the lack of **currying**. Next week, we'll dig into the type system more
deeply and discover `use` — something Elm doesn't have at all.
