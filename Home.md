Welcome to the mygame wiki!

Doc (from Discord)

---

anyone know how to run `case` on `args.inputs.keyboard.key_down.truthy_keys` ?
Mine keeps throwing errors like `unexpected keyword_when, expecting keyword_end`

---

---

```ruby
keys = args.inputs.keyboard.key_held.truthy_keys
  puts keys
  
  if keys.length > 0
    case keys
    when keys.include? :w
      #move character
    when keys.include? :a
      #move character
    when keys.include? :s
      #move character
    when keys.include? :d
      #move character
    else
      #idle
    end
  end
```

case seemed optimal over a bunch of `if` statements, but is that the route to go instead?

---

---

change `case keys` to just `case`
But it'd be better to use ifs in my opinion

---

---

doesn't like the `keys.include?`, think case is already doing some sort of check for you so you wouldn't give it a conditional, just a condition

```ruby
case capacity
when 0
  "You ran out of gas."
when 1..20
  "The tank is almost empty. Quickly, find a gas station!"
when 21..70
  "You should be ok for now."
when 71..100
  "The tank is almost full."
else
  "Error: capacity has an invalid value (#{capacity})"
end
```

---

---

I would do this over your char version, there's some quirks with that
`keyboard.char` either returns key pressed or tick when last pressed
`key_down.char` returns the key, and then keeps returning the key (like how you hold a key in a text editor and it keeps spamming it after a second)
`key_held.char` only returns the current tick
`key_up.char` never returns anything

```ruby
key_held = args.inputs.keyboard.key_held
case
when key_held.w then args.state.player.y += 1
when key_held.a then args.state.player.x -= 1
when key_held.s then args.state.player.y -= 1
when key_held.d then args.state.player.x += 1
end
```

^ this works more consistently

---

---

```ruby
x = 3.randomize(:int)
case x
when 0, 1, 2 then puts 'All x'
end
```

---


---

Q: Alright so, How does one make a bullet that goes in one straight direction up, in dragonruby toolkit?

A: One way of doing it, first, is by representing a bullet with a hash
Like your player, a bullet can have position, size, and a sprite

```ruby
# Example 'bullet' hash, displayed at bottom left corner of screen
# It's a square with width and height of 10
args.outputs.sprites << { x: 0, y: 0, w: 10, h: 10, path: 'some_bullet_sprite.png' }
# path: path to some png
#       You'll get a checkerboard pattern if the png doesn't exist
```

So ok, then what? You want it to move up? So let's change some things

```ruby
# Assign hash to args.state.bullet
args.state.bullet ||= { x: 0, y: 0, w: 10, h: 10, path: '' } # Show a checkerboard for now
# Alter it during tick
args.state.bullet[:y] += 1 # Moves bullet upward

args.outputs.sprites << args.state.bullet # Send bullet so it's actually displayed
```

`args.outputs.sprites << args.state.bullet` does the displaying

the moving of the bullet is by doing, yea you got it
`args.state.bullet[:y] += 1`

```ruby
def tick(args)
  if args.inputs.keyboard.key_down.h
    args.state.bullet = { x: 0, y: 0, w: 10, h: 10, path: '' }
  end
  
  args.state.bullet[:y] += 5 if args.state.bullet
end
```

```ruby
def tick(args)
  args.state.bullets ||= []
  if args.inputs.keyboard.key_down.h
    args.state.bullets << { x: 640, y: 0, w: 10, h: 10, path: '' }
  end
  args.state.bullets.each { |bullet| bullet[:y] += 2 }
  args.outputs.sprites << args.state.bullets
end
```

Let me explain this piece by piece
`args.state.bullets ||= []`
This assigns an array to `args.state.bullets` only if `args.state.bullets` is `false` or `nil`

---

---

A: ok, so if your bullet goes off screen
`args.state.bullets.reject! { |bullet| bullet[:y] >= 720 }`

Q: And this will destroy it?

A: Yea, that removes every bullet that is higher than `720` pixels, in `args.state.bullets`

---

---

You can use `args.inputs.directional_vector` if you don't need complicated movement
  (tracks wasd and arrow keys)

```ruby
vect = args.inputs.directional_vector
if vect
  x += vect.x
  y += vect.y
end
```

---

---

the list of keys for controllers has the following:

```ruby
args.inputs.controller_one.key_held.up
args.inputs.controller_one.key_held.down
args.inputs.controller_one.key_held.left
args.inputs.controller_one.key_held.right
args.inputs.controller_one.key_held.a
args.inputs.controller_one.key_held.b
args.inputs.controller_one.x
args.inputs.controller_one.y
args.inputs.controller_one.key_held.l1
args.inputs.controller_one.key_held.r1
args.inputs.controller_one.key_held.l2
args.inputs.controller_one.key_held.r2
args.inputs.controller_one.key_held.l3
args.inputs.controller_one.key_held.r3
args.inputs.controller_one.key_held.start
args.inputs.controller_one.key_held.select
args.inputs.controller_one.key_held.directional_up
args.inputs.controller_one.key_held.directional_down
args.inputs.controller_one.key_held.directional_left
args.inputs.controller_one.key_held.directional_right
args.inputs.controller_one.left_analog_x_raw,
args.inputs.controller_one.left_analog_y_raw,
args.inputs.controller_one.left_analog_x_perc,
args.inputs.controller_one.left_analog_y_perc,
args.inputs.controller_one.right_analog_x_raw,
args.inputs.controller_one.right_analog_y_raw,
args.inputs.controller_one.right_analog_x_perc,
args.inputs.controller_one.right_analog_y_perc
```

---

---

list of normal alphabet characters

```ruby
# @gtk
    attr_accessor :exclamation_point,
                  :zero, :one, :two, :three, :four,
                  :five, :six, :seven, :eight, :nine,
                  :backspace, :delete, :escape, :enter, :tab,
                  :open_round_brace, :close_round_brace,
                  :open_curly_brace, :close_curly_brace,
                  :open_square_brace, :close_square_brace,
                  :colon, :semicolon, :equal_sign,
                  :hyphen, :space, :dollar_sign,
                  :double_quotation_mark,
                  :single_quotation_mark,
                  :backtick,
                  :tilde, :period, :comma, :pipe,
                  :underscore,
                  :a, :b, :c, :d, :e, :f, :g, :h,
                  :i, :j, :k, :l, :m, :n, :o, :p,
                  :q, :r, :s, :t, :u, :v, :w, :x,
                  :y, :z,
                  :shift, :control, :alt, :meta,
                  :left, :right, :up, :down, :pageup, :pagedown,
                  :char, :plus, :at, :forward_slash, :back_slash, :asterisk,
                  :less_than, :greater_than, :carat, :ampersand, :superscript_two,
                  :circumflex,
                  :question_mark, :section_sign, :ordinal_indicator,
                  :raw_key
```

---