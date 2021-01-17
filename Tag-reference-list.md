# Tag reference list
you can see the tag reference into the script, this is a list of most usable tags:



framedict = {  
"COMM" : "**Comments**",  
"TALB" : "**album**",					#"Album/Movie/Show title"  
"TBPM" : "**bpm**", 					#"BPM (beats per minute)",  
"TCOM" : "**composer**",					#"Composer"  
"TCON" : "**genre**",					#"Content type"  
"TDRC" : "**date**", 					#"Recording time",  
"TEXT" : "**lyricist**",					#Lyricist/Text writer  
"TIT2" : "**title**",  					#"Title/songname/content description"  
"TIT3" : "**subtitle**",					#"Subtitle/Description refinement"  
"TPE1" : "**artist**",					#"Lead performer(s)/Soloist(s)",  
"TPE2" : "**performer**",					#"Band/orchestra/accompaniment",  
"TPE3" : "**band**", 					#"Conductor/performer refinement",  
"TPOS" : "**discnumber**",					#"Part of a set",  
"TRCK" : "**tracknumber**", 				#"Track number/Position in set",  
"TSST" : "**discsubtitle**",				#"Set subtitle",  
"TCMP" : "**compilation**",  
}  

You can also use **.\<ext>** at the end as expression to retrieve the file extension and construct your filename. You can also use any **custom tag** defined in quodlibet.  
