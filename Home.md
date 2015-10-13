Welcome to the pokemon-scraper wiki!



## Pokemon Scraper Lab Review


### Setup Code
Here is the setup code to help get you going.

#### scraper.rb
``` ruby
class Scraper
  attr_accessor :file, :parsed_file, :all_pokemon, :db

  def initialize(db)
    self.db = db
    self.file = File.open("pokemon_index.html")
    self.parsed_file = Nokogiri::HTML.parse(file)
    self.all_pokemon = catch_em_all
  end

  # this method is necessary to make the solution cooler.
  def catch_em_all
    self.all_pokemon = parsed_file.css(".infocard-tall")
  end

  def get_pokemon_name_from(node)
    node.css(".ent-name").text
  end

  def get_pokemon_type_from(node)
    node.css(".itype").text
  end

  def scrape
    all_pokemon.each do |pk_node|
      pk_name = get_pokemon_name_from(pk_node)
      pk_type = get_pokemon_type_from(pk_node)
      Pokemon.save(pk_name, pk_type, db)
    end
  end
end
```
### pokemon.rb
``` ruby
class Pokemon
  attr_accessor :id, :name, :type, :hp, :db

  def self.save(name, type, db)
    db.execute("INSERT INTO pokemon (name, type) VALUES (?, ?)", name, type)
  end

  def self.find(id_num, db)
    pokemon_info = db.execute("SELECT * FROM pokemon WHERE id=?", id_num).first
    Pokemon.new(pokemon_info, db)
  end

  def initialize(attr_array, db)
    @id, @name, @type, @hp = *attr_array
    @db = db
  end

  # def alter_hp(new_hp)
  #   db.execute("UPDATE pokemon SET hp = ? WHERE id = ?", new_hp, id)
  # end
end
```