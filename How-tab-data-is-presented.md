# Interfaces

The main interface for the tab data will be the following:
```Typescript
interface tab_data {
  bpm: number;
  note_sequence: fretting[];
}
```
It uses the interface for a fretting:
```Typescript
interface fretting {
  E?: fret;
  A?: fret;
  D?: fret;
  G?: fret;
  B?: fret;
  e?: fret;
}
```
The interface for a fretting itself uses the fret type for allowed fret numbers:
```Typescript
type fret = 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22;
```

# Examples

Let's say we have the following plain-text tab:
```
BPM: 60
TABS:
e |-----0-----3-----1-----0-----|
B |-----1-----0-----1-----0-----|
G |-----2-----0-----2-----1-----|
D |-----2-----0-----3-----2-----|
A |-----0-----2-----3-----2-----|
E |-----------3-----1-----0-----|
```
It will be presented as the following json:
```JSON
{
  "bpm": 60,
  "note_sequence": [
    { "e": 0, "B": 1, "G": 2, "D": 2, "A": 0 },
    { "e": 3, "B": 0, "G": 0, "D": 0, "A": 2, "E": 3 },
    { "e": 1, "B": 1, "G": 2, "D": 2, "A": 3, "E": 1 },
    { "e": 0, "B": 0, "G": 1, "D": 1, "A": 2, "E": 0 }
  ]
}
```
