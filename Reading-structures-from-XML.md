Assuming you have a program that has some configuration, and this configuration must be stored in some file and this file can be edited manually. You have a few configurations and only one of them is used, but you don't what to use more than one file to store them.
Classical solution for this task would be properties [ini](https://en.wikipedia.org/wiki/INI_file) files. The core issue of such an approach, user can make a typo in such a file, and if this file is not really a trivial, user cannot check for the error before running a program. 
Well known alternative for properties file - is XML. XML can be validated before your program is actually started. Including markup roles as well as for the content with XSD or legacy DTD. So you'd like to use XML and you don't want this XML have a big nesting level, so that it will be human readable and would not contain large amount of markup data. Other words you'd like to use XML attributes as well.

So we will use following XML:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configurations>
	<configuration id="0" enabled="true">
		<name>Test configuration 0</name>
	</configuration>
	<configuration id="1" enabled="false">
		<name>Test configuration 1</name>
	</configuration>
</configurations>
```

Let's implement the configuration read using IO.  

For example - configuration is represented as the following POD structure:

```c++
struct configuration
{
	std::size_t id;
	bool enabled;
	std::string name;
};
```

And those structures should be stored in the std::vector container

Algorithm will be simple:
* Open a file and construct XML reader
* Define a function to read xml attributes and nesting tags
* Read xml tags into structures, and save them in std::vector

The code will looks like following:

```c++
// for converting characters into std::size_t
// can be replaced with boost lexical_cast
// or std::string_stream etc.
typedef io::xml::lexical_cast_traits<std::size_t> size_t_cast;
// same this for bool type
typedef io::xml::lexical_cast_traits<bool> bool_cast;

// Read a single configuration structure from XML reader
static configuration read_configuration(io::unsafe<io::xml::reader>& rd) {
	configuration ret;
	io::xml::start_element_event bev = rd.next_tag_begin();
		// read id field from attribute
		io::const_string tmp = bev.get_attribute("","id").first;
	  	ret.id = size_t_cast::from_string( tmp.data() );
                // read enabled field from attribute
	  	tmp = bev.get_attribute("", "enabled").first;
	  	ret.enabled = bool_cast::from_string( tmp.data() );
	  	// read name field from nesting tag <name> tag
		bev = rd.next_tag_begin(); // drop to next tag
		  ret.name = std::string( rd.next_characters().data() );
		rd.next_tag_end();
	// drop to </configuration>
	rd.next_tag_end();
	return ret;
}

int main(int argc, const char** argv)
{
        // Open a configuration xml file, and construct XML reader object
	io::file sf("test-config.xml");
	std::error_code ec;
	io::xml::s_source src = io::xml::source::create(ec, sf.open_for_read(ec) );
        // check for error coder, and exit the program if there were any
	io::check_error_code( ec );
        // construct the low-level streaming parser
	io::xml::s_event_stream_parser psr = io::xml::event_stream_parser::open(ec, std::move(src) );
	io::check_error_code( ec );
        // construct high level XML reader, use unsafe wrapper to avoid multiple calls to check_error_code
        io::unsafe<io::xml::reader> rd( std::move(psr) );

        // a vector to store configuration structures  
        std::vector<configuration> configurations;
	
        // Drop reader to <configurations>
	rd.next_tag_begin();

	// De-serialize configurations in loop
	rd.to_next_state();
	while( rd.is_tag_begin_next() ) {
           configurations.emplace_back( read_configuration(rd) );
	   rd.to_next_state();
	}

	return 0;
}

```
[Complete example](https://github.com/incoder1/IO/tree/master/examples/xml_parse_to_structures)

More complex example with nested element list. 

An XML:

```xml
<?xml version="1.0"?>
<data>
    <country name="Liechteinstein">
        <rank>1</rank>
        <year>2008</year>
        <gdppc>141100</gdppc>
        <neighbor name="Austria" direction="E"></neighbor>
        <neighbor name="Switzerland" direction="W"/>
    </country>
    <country name="Singapore">
        <rank>4</rank>
        <year>2011</year>
        <gdppc>59900</gdppc>
        <neighbor name="Malaysia" direction="N"/>
    </country>
    <country name="Panama">
        <rank>68</rank>
        <year>2011</year>
        <gdppc>13600</gdppc>
        <neighbor name="Costa Rica" direction="W"/>
        <neighbor name="Colombia" direction="E"/>
    </country>
</data>
```
Parsing code
```c++
#include <iostream>
#include <vector>

#include <files.hpp>
#include <xml_reader.hpp>
#include <xml_lexcast.hpp>

typedef io::xml::lexical_cast_traits<std::size_t> size_t_cast;
typedef io::xml::lexical_cast_traits<int> int_cast;
typedef io::xml::lexical_cast_traits<uint16_t> short_cast;


struct neighbor
{
	io::const_string name;
	char direction;
};

struct country {
	io::const_string name;
	int rank;
	uint16_t year;
	std::size_t gdppc;
	std::vector<neighbor> neighbors;
};

static neighbor read_neighbor(io::unsafe<io::xml::reader>& rd)
{
	io::xml::start_element_event sel = rd.next_tag_begin();
	// if <neighbor name="Austria" direction="E"></neighbor>
	// drop to </neighbor>
	if( !sel.empty_element() )
		rd.next_tag_end();
	neighbor ret;
	ret.name = sel.get_attribute("","name").first;
	ret.direction = sel.get_attribute("","direction").first.data()[0];
	return ret;
}

static country read_country(io::unsafe<io::xml::reader>& rd)
{
	io::xml::start_element_event ev = rd.next_tag_begin();

	country ret;

	// read name from attribute
	ret.name = ev.get_attribute("","name").first;

	// read rank from tag
	ev = rd.next_tag_begin();
	ret.rank = int_cast::from_string( rd.next_characters().data() );
	rd.next_tag_end();

	// read year
	ev = rd.next_tag_begin();
	ret.year = short_cast::from_string( rd.next_characters().data() );
	rd.next_tag_end();

	// read gdppc
	ev = rd.next_tag_begin();
	ret.gdppc = size_t_cast::from_string( rd.next_characters().data() );
	rd.next_tag_end();

	do {
		if( rd.is_characters_next() ) {
			if( !rd.next_characters().blank() ) {
				throw new std::runtime_error("XML markup error");
			}
		}
		if( rd.is_tag_begin_next() )
			ret.neighbors.emplace_back( read_neighbor(rd) );
	} while( !rd.is_tag_end_next() );

	// drop to </country>
	rd.next_tag_end();

	return ret;
}

std::ostream& operator<<(std::ostream& to,const country& cnt)
{
	to << " name: " << cnt.name;
	to << "\n rank: " << cnt.rank;
	to << "\n year: " << cnt.year;
	to << "\n gdppc: " << cnt.gdppc;
	if( ! cnt.neighbors.empty() ) {
		to << "\n " << cnt.neighbors.size() << " neighbors:" << std::endl;
		for(neighbor n: cnt.neighbors) {
			to << "\t name: " << n.name;
			to << " direction: " << n.direction;
			to << std::endl;
		}
	}
	return to;
}


int main(int argc, const char** argv)
{

	io::file sf("countries.xml");
	if( !sf.exist() ) {
		std::cerr << sf.path() << " is not exist" << std::endl;
		return -1;
	}
	std::error_code ec;
	io::xml::s_event_stream_parser psr = io::xml::event_stream_parser::open(ec, sf.open_for_read(ec) );
	io::check_error_code( ec );

	io::unsafe<io::xml::reader> rd( std::move(psr) );
	// goto <data>
	io::xml::start_element_event start_el = rd.next_tag_begin();
	if( !start_el.name().equal("","data") ) {
		std::cerr << "Unexpected element: " << start_el.name().local_name() << std::endl;
		return -1;
	}

	std::vector<country> countries;
	do {
		if( rd.is_characters_next() ) {
			if( !rd.next_characters().blank() ) {
				throw new std::runtime_error("XML markup error");
			}
		}
		if( rd.is_tag_begin_next() )
			countries.emplace_back( read_country(rd) );
	} while( !rd.is_tag_end_next() );
    // drop to </data>
	rd.next_tag_end();

	// show result
	std::cout << countries.size() << " countries read from XML" << std::endl;

	for(auto cnt: countries) {
		std::cout << cnt;
	}

	return 0;
}
```
