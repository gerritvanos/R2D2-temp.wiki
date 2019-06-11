# Tests
## software tests:
All software tests currently available are testing functionality of the cursor part of the display, for these tests a display_dummy_c was used since the display implementations itself use hardware I2C. At this point in time there is no way to create a "mock" I2C interface so all classes relying on the use of I2C can only be tested using hardware tests. Since only the cursors can be tested this section will only contain a few tests. below follows an explanation for each test. The test code can be found [here](https://github.com/R2D2-2019/display/blob/master/test/main.cpp) also for each test the part of code used will be available on this page. In the following part coordinates and color values will be displayed using (x,y) for positions and (red,green,blue) for colors. For all tests the `st7735_128x160_s` is used this means that the display_dummy_c has a width of 128 pixels and a height of 160 pixels.

### Cursor initialization:
When a cursor is first created its position is set to (0,0) and its color to (0,0,0) meaning black.
This can be tested by creating a cursor and getting the before mentioned values. 

<details> <summary>Code</summary>

```C++
/*
* Tests the default initialization of the cursors.
* The cursor used is the open_cursor
*/
TEST_CASE("Default cursor initialization", "[cursor]") {
	// Dummy display does nothing in set_pixel
	// The chosen screen defines the dimensions it has
	r2d2::display::display_dummy_c<r2d2::display::st7735_128x160_s> test_display;
	auto curs =  test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

	REQUIRE(curs.cursor_x  ==  0);
	REQUIRE(curs.cursor_y  ==  0);
	REQUIRE(curs.cursor_color  ==  hwlib::color(0, 0, 0));
}
```
</details>

### Manipulating the cursor position:
This test focuses  on changing the cursor position around on the screen, it starts at at (0,0) in this test 2 positions are tested which are the following, (50,75) and (125,30) both positions are tested using the same cursor first setting it to (50,75) then checking if the cursor is at the correct position, then setting it to (125,30) and checking again if the cursor is at the correct position. **Note:** these test only include moving the cursor around within the screen bounds the out of bounds check is tested in another test.

<details> <summary>Code</summary>

``` C++
/*
* Testing the cursor position manipulation using the set_cursor_position frame
* The cursor used is the open_cursor
*
* The test will move the cursor to 50,75 and then to 125,30
*/

TEST_CASE("Manipulate cursor position", "[cursor]") {
	// Dummy display does nothing in set_pixel
	r2d2::display::display_dummy_c<r2d2::display::st7735_128x160_s>	test_display;

	SECTION("To 50,75") {
		test_display.set_cursor_position(
		static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR), 50, 75);  

		auto cursor_first =  test_display.get_cursor(static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));

		REQUIRE(cursor_first.cursor_x  ==  50);
		REQUIRE(cursor_first.cursor_y  ==  75);
	}

	SECTION("To 125,30") {
		test_display.set_cursor_position(
		static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR), 125, 30);
		
		auto cursor_second =  test_display.get_cursor(
		static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));
		
		REQUIRE(cursor_second.cursor_x  ==  125);
		REQUIRE(cursor_second.cursor_y  ==  30);
	}
}
```
</details>

### Manipulating the cursor position through character writing:
The previous test focused on setting the cursors position through giving it specific values, this test checks if the cursor moves the correct amount after writing a character. The font used for writing characters is 8 pixels wide, so after each character the cursor should have moved 8 pixels.
The test is made up out of two parts, one checking the cursor movement within the screen bounds and the other out of the screen bounds. The string used to test the cursor placement is the following `Test!` this sting has a length of 5 characters and the cursor should move 5*8 = 40 pixels to the right  after writing the string. While writing characters the Y position is not manipulated. Both tests use the same test display the below code is shared for both tests:

<details><summary>Code</summary>

``` C++
TEST_CASE("Manipulate cursor position through character writing",
"[cursor, internal_communication]") {
	// The bus itself doesn't take any constructor arguments
	r2d2::mock_comm_c mock_bus;
	// Dummy display does nothing in set_pixel
	r2d2::display::display_dummy_c<r2d2::display::st7735_128x160_s> test_display;
 
	r2d2::display::module_c module(mock_bus, test_display);
```

#### within bounds:
In this part of the test the cursor starts at (50,75) this results in 128-50=78 remaining pixels on the right side of the cursor, so after writing the string the cursor should still be within the screen bounds and at the position (90,75).  

<details><summary>Code</summary>

```C++
SECTION("Within bounds") {
	constexpr  uint8_t start_x =  50;
	constexpr  uint8_t start_y =  75;
	constexpr  uint8_t string_length =  5;
	// Send the cursor to 50,75
	auto frame_pos = mock_bus.create_frame<r2d2::frame_type::CURSOR_POSITION>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR),start_x, start_y})

	// Actually place the frame on the bus, so the module
	// can see and process it.
	mock_bus.accept_frame(frame_pos);

	// Manually call the process function on the module
	// to allow it to process everything.
	module.process();
 
	// Sanity check
	auto cursor_pre =  test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));
 
	REQUIRE(cursor_pre.cursor_x  == start_x);
	REQUIRE(cursor_pre.cursor_y  == start_y);

	auto frame_char =  mock_bus.create_frame<
	r2d2::frame_type::DISPLAY_8X8_CHARACTER_VIA_CURSOR>(
	{static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR),
	{'T', 'e', 's', 't', '!'}});

  	mock_bus.accept_frame(frame_char);
	module.process();
	auto cursor_post =  test_display.get_cursor(
	static_cast<uint8_t>(r2d2::claimed_display_cursor::OPEN_CURSOR));
	
	REQUIRE(cursor_post.cursor_x  == start_x + (string_length *  8));
	REQUIRE(cursor_post.cursor_y  == start_y);
}
```

#### out of bounds:


## hardware tests:
Not available at this point in time, are in the making.