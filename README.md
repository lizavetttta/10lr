import java.util.*;

public class MinimalDeck {
    private List<String> deck = new ArrayList<>();
    private Set<String> dealt = new HashSet<>();
    
    public MinimalDeck() {
        // Создаем упрощенную колоду
        String[] suits = {"♥", "♦", "♣", "♠"};
        String[] values = {"2","3","4","5","6","7","8","9","10","J","Q","K","A"};
        
        for (String suit : suits) {
            for (String value : values) {
                deck.add(value + suit);
            }
        }
    }
    
    public void shuffle() {
        Collections.shuffle(deck);
    }
    
    public String deal() {
        if (deck.isEmpty()) return null;
        String card = deck.remove(0);
        dealt.add(card);
        return card;
    }
    
    public boolean returnCard(String card) {
        if (dealt.contains(card) && !deck.contains(card)) {
            deck.add(card);
            dealt.remove(card);
            return true;
        }
        return false;
    }
    
    public void print() {
        System.out.println("Колода (" + deck.size() + "): " + deck);
    }
    
    public static void main(String[] args) {
        MinimalDeck deck = new MinimalDeck();
        deck.shuffle();
        
        System.out.println("Сдаем 5 карт:");
        for (int i = 0; i < 5; i++) {
            System.out.println(deck.deal());
        }
        
        deck.print();
    }
}
