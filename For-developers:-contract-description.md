### [FairFight.sol](https://github.com/Mycelium-Lab/FairFight/blob/master/evm/contracts/FairFight.sol)

#### Setters:

##### [create()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/FairFight.sol#L73)
```
event CreateFight(uint256 indexed ID, address indexed owner, IERC20 indexed token);

/// @notice Creates new fight with provided params. Checks if sender is not busy and all the params are valid. Emits CreateFight event.
/// @param amountPerRound - Amount of native currency/token that we add/subtract to/from the base deposit for kill/death.
/// @param rounds - Amount of rounds to play.
/// @param playersAmount - Maximum amount of players to join this fight.
/// @param token - Player can set what token to play (from the list of allowed). If address(0) means native currency.
/// @return ID - Id of created fight.
function create(
    uint256 amountPerRound,
    uint256 rounds,
    uint256 playersAmount,
    IERC20 token
) external payable whenNotPaused returns (uint256 ID)
```

##### [join()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/FairFight.sol#L119)
```
event JoinFight(uint256 indexed ID, address indexed player, IERC20 indexed token);

/// @notice Allows player to join the fight if he can. Emits JoinFight event.
/// @param ID - Id of the fight.
function join(uint256 ID) external payable whenNotPaused
```

##### [finish()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/FairFight.sol#L157C9-L157C9)
```
event FinishFight(
    uint256 indexed ID,
    address indexed player,
    uint256 amount, 
    IERC20 indexed token
);

/// @notice Finish fight, claim rewards. If amount more than baseAmount than send fee to feeCollector. Emits FinishFight event.
/// @dev If fight was already finished we will not update finish time.
/// @param ID - Id of the fight.
/// @param amount - Amount on the end of the fight.
/// @param r - Part of signature.
/// @param v - Part of signature.
/// @param s - Part of signature.
function finish(
    uint256 ID,
    uint256 amount,
    bytes32 r,
    uint8 v,
    bytes32 s
) external nonReentrant 
```

##### [withdraw()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/FairFight.sol#L194C14-L194C14)
```
event Withdraw(uint256 indexed ID, address indexed owner, IERC20 indexed token);

/// @notice Withdraw baseAmount from fight and finish it if no one has joined it. Emits Withdraw event.
/// @param ID - Id of the fight.
function withdraw(uint256 ID) external nonReentrant
```

#### Getters:

##### [getPlayerFullFights()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/FairFight.sol#L217)
```
/// @notice Returns player's full fights.
/// @param player - Player whom fights to get.
/// @param amount - Amount of fights to return.
/// @return playerFights - Array of fights.
function getPlayerFullFights(
    address player,
    uint256 amount
) external view returns (Fight[] memory)
```

##### [getChunkFights()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/FairFight.sol#L240C22-L240C22)
```
/// @notice Returns chunk of fights.
/** 
    @dev For example if _fightsAmount = 30 and chunk index = 0 we will return chunk of battles with ids [29...20];
    if _fightsAmount = 30 and chunk index = 10 we will return chunk of battles with ids [19...10];
    if _fightsAmount = 30 and chunk index = 20 we will return chunk of battles with ids [9...0].
**/
/// @param index - Index of chunk in array.
/// @param amount - Amount of fights to return in one chunk.
/// @return chunk - Chunk of Fights.
function getChunkFights(
    uint256 index,
    uint256 amount
) external view returns (Fight[] memory)
```

##### [getFightPlayers()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/FairFight.sol#L259)
```
/// @notice Returns fight players.
/// @param ID - Id of the fight.
/// @return fightPlayers - Addresses of players of the fight.
function getFightPlayers(
    uint256 ID
) external view returns (address[] memory) 
```

### [Shop.sol](https://github.com/Mycelium-Lab/FairFight/blob/master/evm/contracts/NFT/FFShop.sol)

#### Setters:

##### [buy()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/NFT/FFShop.sol#L67)
```
event Buy(
    address indexed buyer, 
    IFFNFT indexed propertyType,
    IERC20 indexed token, 
    uint256 propertyID,
    uint256 price
);
/*
    @notice Allows to buy NFT for a certain price and a certain token. each NFT is divided into a property IDs
    Which means, for example, character 1, character 2 or armor 3, armor 4, and so on.
*/
///@dev Emits Buy() event
function buy(IFFNFT propertyType, IERC20 token, uint256 propertyID) external checkWork
```

#### Getters:

##### [prices()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/NFT/FFShop.sol#L28)

```
///@notice NFT => Token => PropertyID
mapping (IFFNFT => mapping(IERC20 => uint256[])) public prices;
```

### [Lootbox.sol](https://github.com/Mycelium-Lab/FairFight/blob/master/evm/contracts/Lootbox/Lootbox.sol)

#### Setters:

##### [buy()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/Lootbox/Lootbox.sol#L92)

```
event Loot(address indexed looter, IFFNFT indexed nft, uint256 indexed propertyId);
event Buy(address indexed looter, IERC20 indexed token, uint256 price);

///@notice Allows to buy a lootbox for a certain price and certain token
///@dev Emits events Buy() and Loot()
function buy() external whenNotPaused
```

#### Getters:

##### [price()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/Lootbox/Lootbox.sol#L28)

```
uint256 public price;
```

##### [paymentToken()](https://github.com/Mycelium-Lab/FairFight/blob/58e6bafde02a4dfd9d9a0bf11cfaeb1323fdea47/evm/contracts/Lootbox/Lootbox.sol#L31C25-L31C37)

```
IERC20 immutable paymentToken;
```