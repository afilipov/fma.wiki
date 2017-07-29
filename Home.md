# Welcome to the fma wiki!

How to change the input range?

Example for 16 bits input value:

**From:**

struct moving_average {
    uint16_t sum:12;
    uint16_t pos: 4;
};

**To:**

struct moving_average {
    uint32_t sum:28;
    uint32_t pos: 4;
};

**From:**
#define MAX_INPUT_VALUE 255

**To:**
#define MAX_INPUT_VALUE 63535

**From:**
static uint8_t array_avr[MAX_ARRAY_SIZE] = {0};

**To:**
static uint16_t array_avr[MAX_ARRAY_SIZE] = {0};