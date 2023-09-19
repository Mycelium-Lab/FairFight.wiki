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
