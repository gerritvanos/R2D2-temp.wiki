# Tests
## software tests:
All software tests currently available are testing functionality of the cursor part of the display, for these tests a display_dummy_c was used since the display implementations itself use hardware I2C. At this point in time there is no way to create a "mock" I2C interface so all classes relying on the use of I2C can only be tested using [hardware tests](## hardware tests:). Since only the cursors can be tested this section will only contain a few tests. below follows an explanation for each test. The test code can be found [here](https://github.com/R2D2-2019/display/blob/master/test/main.cpp) also for each test the part of code used will be available on this page. In the following part coordinates and color values will be displayed using (x,y) for positions and (red,green,blue) for colors. For all tests the `st7735_128x160_s` is used this means that the display_dummy_c has a width of 128 pixels and a height of 160 pixels.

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

## hardware tests: