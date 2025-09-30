CXX = g++
CXXFLAGS = -std=c++17 -Wall -Wextra -pedantic -g
SRCS = main.cpp Game.cpp Map.cpp Cell.cpp Player.cpp Enemy.cpp EnemyBuilding.cpp
OBJS = $(SRCS:.cpp=.o)

all: game

%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@

game: $(OBJS)
	$(CXX) $(CXXFLAGS) $(OBJS) -o game

clean:
	rm -f $(OBJS) game
