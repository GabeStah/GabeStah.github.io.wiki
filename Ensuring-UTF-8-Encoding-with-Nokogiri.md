Be weary of incorrect encoding when parsing HTML or other provided characters.  For example:

`Nokogiri::HTML(open("http://us.battle.net/wow/en/forum/topic/#{self.topic_id}"))`

Can return non-utf8 encoding.  The fix is to use the `open(...).read` method instead:

`Nokogiri::HTML(open("http://us.battle.net/wow/en/forum/topic/#{self.topic_id}").read)`