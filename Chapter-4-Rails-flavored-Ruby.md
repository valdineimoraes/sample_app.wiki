## Section 4.2.2 - Strings
### 1 - Assign variables city and state to your current city and state of residence. (If residing outside the U.S., substitute the analogous quantities.)

`city = "Guarapuava"`
`state = "PR"`

### 2 - Using interpolation, print (using puts) a string consisting of the city and state separated by a comma and a space, as in “Los Angeles, CA”.

`puts "#{city}, #{state}"`

## 3 - Repeat the previous exercise but with the city and state separated by a tab character.

`puts "#{city}\t#{state}"`

### 4 - What is the result if you replace double quotes with single quotes in the previous exercise?

`Interpolation does not occur and the entire text is shown`

## Section 4.2.3 - Objects and message passing
### 1 - What is the length of the string “racecar”?
`"racecar" . lenght`
`7`

### 2 - Confirm using the reverse method that the string in the previous exercise is the same when its letters are reversed.

`"racecar".reverse`
`"racecar"`

### 3 - Assign the string “racecar” to the variable s. Confirm using the comparison operator == that s and s.reverse are equal.

`s = "racecar"`
`if s == s.reverse`
`puts "The strings are equals"`
`end`
`"The strings are equals"`

### 4 - What is the result of running the code shown in Listing 4.9? How does it change if you reassign the variable s to the string “onomatopoeia”? Hint: Use up-arrow to retrieve and edit previous commands.

` s = "racecar"`
`puts "It's a palindrome!" if s == s.reverse`
`"It's a palindrome!"`
`nil`

` s = "onomatopoeia"`
`puts "It's a palindrome!" if s == s.reverse`
`nill`

## 4.2.4 Method definitions
### 1 - By replacing FILL_IN with the appropriate comparison test shown in Listing 4.10, define a method for testing palindromes. Hint: Use the comparison shown in Listing 4.9.
`if s == s.reverse`

### 2 - By running your palindrome tester on “racecar” and “onomatopoeia”, confirm that the first is a palindrome and the second isn’t.

`irb(main):007:0> s = "racecar"`
`=> "racecar"`
`irb(main):008:0> puts "its a palindrome" if s == s.reverse`
`its a palindrome`
`=> nil`

`irb(main):009:0> s = "onomatopeia"`
`=> "racecar"`
`irb(main):008:0> puts "its not a palindrome" if s == !s.reverse`
`its not a palindrome`
`=> nil`


### 3 - By calling the nil? method on palindrome_tester("racecar"), confirm that its return value is nil (i.e., calling nil? on the result of the method should return true). This is because the code in Listing 4.10 prints its responses instead of returning them.

`palindrome_tester("racecar").nil?`
`it's a palindrome!`
`true`

## 4.3.1 Arrays and ranges
### 1 - Assign a to be to the result of splitting the string “A man, a plan, a canal, Panama” on comma-space.

`irb(main):010:0>  a = "A man, a plan, a canal, Panama".split(", ")`
`=> ["A man", "a plan", "a canal", "Panama"]`


### Assign s to the string resulting from joining a on nothing.

`irb(main):011:0> s = a.join`
`=> "A mana plana canalPanama"`

### Split s on whitespace and rejoin on nothing. Use the palindrome test from Listing 4.10 to confirm that the resulting string s is not a palindrome by the current definition. Using the downcase method, show that s.downcase is a palindrome.

`irb(main):012:0> s.split(' ')`
`=> ["A", "mana", "plana", "canalPanama"]`

`irb(main):013:0> palindrome_tester(s)`
`It's not a palindrome!`
`=> nil`

`irb(main):014:0> palindrome_tester(s.downcase)`
`It's a palindrome!`
`=> nil`

### What is the result of selecting element 7 from the range of letters a through z? What about the same range reversed? Hint: In both cases you will have to convert the range to an array.

`irb(main):015:0> a = ('a'..'z').to_a`
`=> ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o", "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z"]`
`irb(main):016:0> a[7]`
`=> "h"`

`irb(main):017:0> a.reverse[7]`
`=> "s"`

## 4.3.2 - Blocks
### 1 - Using the range 0..16, print out the first 17 powers of 2.

`irb(main):001:0> (0..17).map {|i| 2**i}`
`=> [1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048, 4096, 8192, 16384, 32768, 65536, 131072]`

### 2 - Define a method called yeller that takes in an array of characters and returns a string with an ALLCAPS version of the input. Verify that yeller(['o', 'l', 'd']) returns "OLD". Hint: Combine map, upcase, and join.

irb(main):002:0> def yeller(s)
irb(main):003:1> s = s.map(&:upcase).join
irb(main):004:1> return a
irb(main):005:1> end
=> :yeller
irb(main):007:0> yeller(['o', 'l', 'd'])
=> "OLD"


### 3 - Define a method called random_subdomain that returns a randomly generated string of eight letters.

`irb(main):008:0> def random_subdomain`
`irb(main):009:1> random = (('a'..'z').to_a.shuffle)[0..7].join`
`irb(main):010:1> return random`
`irb(main):011:1> end`
`=> :random_subdomain`
`irb(main):012:0> random_subdomain`
`=> "gbvwitoe"`


### 4 - By replacing the question marks in Listing 4.12 with the appropriate methods, combine split, shuffle, and join to write a function that shuffles the letters in a given string.

`irb(main):013:0> def string_shuffle(s)`
`irb(main):014:1> s.split('').shuffle.join`
`irb(main):015:1> end`
`=> :string_shuffle`
`irb(main):021:0> string_shuffle('foobar')`
`=> "oarfob"`

## 4.3.3 Hashes and symbols
### Define a hash with the keys 'one', 'two', and 'three', and the values 'uno', 'dos', and 'tres'. Iterate over the hash, and for each key/value pair print out "'#{key}' in Spanish is '#{value}'".

`irb(main):022:0> hash = {one: "uno", two: "dos", three: "tres"}`
`=> {:one=>"uno", :two=>"dos", :three=>"tres"}`
`irb(main):023:0> hash.each do |key, value|`
`irb(main):024:1* puts "'#{key}' in Spanish is '#{value}'."`
`irb(main):025:1> end`
`'one' in Spanish is 'uno'.`
`'two' in Spanish is 'dos'.`
`'three' in Spanish is 'tres'.`
`=> {:one=>"uno", :two=>"dos", :three=>"tres"}`
`irb(main):026:0> `

### Create three hashes called person1, person2, and person3, with first and last names under the keys :first and :last. Then create a params hash so that params[:father] is person1, params[:mother] is person2, and params[:child] is person3. Verify that, for example, params[:father][:first] has the right value.

`irb(main):027:0> person1 = {first: "Valdinei", last:"Moraes"}`
`=> {:first=>"Valdinei", :last=>"Moraes"}`
`irb(main):028:0> person2 = {first: "Marilene", last:"Lacerda"}`
`=> {:first=>"Marilene", :last=>"Lacerda"}`
`irb(main):029:0> person3 = {first: "Emanuele", last:"Moraes"}`
`=> {:first=>"Emanuele", :last=>"Moraes"}`
`irb(main):030:0> params = {:father => person1, :mother => person2, :child => person3}`
`=> {:father=>{:first=>"Valdinei", :last=>"Moraes"}, :mother=>{:first=>"Marilene", :last=>"Lacerda"}, :child=>{:first=>"Emanuele", :last=>"Moraes"}}`
`irb(main):031:0> params[:father][:first]`
`=> "Valdinei"`
`irb(main):032:0> params[:mother][:first]`
`=> "Marilene"`
`irb(main):033:0> params[:child][:first]`
`=> "Emanuele"`


### Define a hash with symbol keys corresponding to name, email, and a “password digest”, and values equal to your name, your email address, and a random string of 16 lower-case letters.


### Find an online version of the Ruby API and read about the Hash method merge. What is the value of the following expression?



