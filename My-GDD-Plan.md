planning of game aspects:

<img width="2360" height="1640" alt="image" src="https://github.com/user-attachments/assets/38c92059-8d19-4b12-9672-3e0e69c3ea6d" />
made a layout for the first area design this helped streamline the process of figuring out the locations of objects as well as desired mechanics like the breakable walls, rest locations, Switches, Doorways, enemy spawn locations as well as spike locations

pseudocode of code - Movement And Climbing

```cs
public class PlayerMovement : MonoBehaviour
{
    [SerializeField]
    FlowCamera PrefabCamera;
    public FlowCamera CurrentCamera;

    private Vector2 m_moveAmt;
    private bool isjumpHeld; // Clicking jump
    private bool isHeldJump; // holding jump
    private bool isOnGround;
    private bool canJumpAgain = true;

    public Rigidbody2D rb;

    [SerializeField]
    public LayerMask groundMask;
    public Vector2 LastStableGround;

    public float moveSpeed = 5;
    public float jumpPower = 5;
    public float jumpTimeHoldable;

    [Header("Climbing")]
    public bool UnlockedClimbing;
    public bool isClimbing;
    public float ClimbSpeed;
    public bool StillClimbing = false;

    private void Awake()
    {
        rb = GetComponent<Rigidbody2D>();
        canJumpAgain = true;


        CurrentCamera = Instantiate(PrefabCamera, this.GetComponent<PlayerStats>().lastRestLocation, new Quaternion(0, 0, 0, 0));
        CurrentCamera.player = this.gameObject;
        //this.GetComponent<PlayerStats>().UICanvas.GetComponent<Canvas>().worldCamera = CurrentCamera.transform.GetChild(0).GetComponent<Camera>();
    }
    private void Update()
    {
        Debug.DrawRay(this.transform.position, Vector2.down * 1.0f, Color.red);
    }
```

this also holds the public variables to make it easy to change any variable names and keeps them in groups for ease of reading

I use a instance system to make it so each spawned player will get there own camera which also sets the current camera into the code this is useful for the flow camera script following the player so the player can add data to the follow camera

```cs
    private void FixedUpdate()
    {
        Jump();
        if (this.gameObject.GetComponent<PlayerStats>().currentlyDead == false && this.gameObject.GetComponent<PlayerStats>().AbleToMove && !isClimbing)
        {
            Walking();
        }
        else if (this.gameObject.GetComponent<PlayerStats>().currentlyDead == false && this.gameObject.GetComponent<PlayerStats>().AbleToMove && isClimbing)
        {
            Climbing();
        }
    }
```

I used fixed update so then differing fps between computers will not increase or reduce the amount of movement and jump speed from the players perspective which could make the game unplayable


```cs
    public void Jump()
    {
        if (this.gameObject.GetComponent<PlayerStats>().currentlyDead == false && this.gameObject.GetComponent<PlayerStats>().AbleToMove == true)
        {
            isOnGround = Groundcheck(1f);
            // if is the jump button held
            if (isjumpHeld)
            {
                //if (isClimbing)
                //{
                //    isClimbing = false;
                //}

                // and if the player is on ground
                if (isOnGround)
                {
                    LastStableGround = this.transform.position;
                    // can the player jump again, thisis the lock.
                    if (canJumpAgain)
                    {
                        rb.AddForce(new Vector2(0, jumpPower), ForceMode2D.Impulse);
                        canJumpAgain = false;
                        StartCoroutine(DelayedJump());
                    }
                }
                else if (isHeldJump)
                {
                    rb.AddForce(new Vector2(0, jumpPower));
                }

            }
        }
    }
```

the jump part of the scripts uses a raycast to find if there is a object with the ground layer mask on the object. 
so the player can only jump when on a piece of ground or platform this stops the player repeatedly clicking space to fly
also used is a coroutine which is started at the end to make sure there is no accidental multi jumps between the first click and the ray cast leaving the ground


```cs
    public void MoveInput(InputAction.CallbackContext context)
    {
        m_moveAmt = context.ReadValue<Vector2>();
    }

    public void JumpInput(InputAction.CallbackContext context)
    {
        if (context.started)
        {
            isHeldJump = true;
        }
        if (context.performed)
        {
            isHeldJump = false;
        }
        isjumpHeld = context.ReadValue<float>() > 0;
    }

    public void Walking()
    {
        rb.position = new Vector2(rb.position.x + (m_moveAmt.x * moveSpeed), rb.position.y);
    }
```

inputs and basic left right movement which used the inputaction.callbackcontext so then I can have it interact with unity's 'new' input system to make game inputs easier to add more controllers input like the controller on the arcade machine

```cs
    public bool Groundcheck(float Length)
    {
        RaycastHit2D hit;

        hit = Physics2D.Raycast(this.transform.position, Vector2.down, Length, groundMask);
        Debug.DrawRay(this.transform.position, Vector2.down, Color.red);
        
        return hit;
    }
    public void ReturnToStable()
    {
        this.transform.position = LastStableGround;
    }
    IEnumerator DelayedJump()
    {
        yield return new WaitForSeconds(.15f);
        canJumpAgain = true;
    }
}
```

its the ray cast stated in the jump script above

sets the location of the player mainly used for spikes

this is the coroutine made from ienumerator that allows the delay of a command after the yeild which uses the wait for second

_**Stretch Goal**_

```cs
    public void Climbing()
    {
        Debug.Log("Climbing");

        if (isjumpHeld)
        {
            Debug.Log("Letting Go");

            isClimbing = false;
            StillClimbing = false;
        }

        isOnGround = Groundcheck(1f);
        if (isOnGround && m_moveAmt.y != 0)
        {
            Debug.Log("Start Climbing");
            rb.position = new Vector2(rb.position.x, rb.position.y + (m_moveAmt.y * ClimbSpeed));
            StillClimbing = true;
        }
        else if (StillClimbing && m_moveAmt.y != 0)
        {
            Debug.Log("Continue Climbing");

            rb.position = new Vector2(rb.position.x, rb.position.y + (m_moveAmt.y * ClimbSpeed));
            if (isjumpHeld && 0 != m_moveAmt.x)
            {
                isClimbing = false;
                StillClimbing = false;
            }
        }
        else if (isOnGround && 0 != m_moveAmt.x)
        {
            Debug.Log("Walked Away");

            isClimbing = false;
            StillClimbing = false;
        }
    }
```

it checks if the player is next to a climbable wall if so i then checks if the player uses 'w' or 's' with 'w' it moves the player with a boost due to pushing of the ground to start climbing once it does so it checks if the player is still pushing to continue climbing and if the player ever clicks the 'jump' key it lets go and sends the player flying in the direction their facing

Flow Chart
<img width="1173" height="844" alt="image" src="https://github.com/user-attachments/assets/19b5ca1a-4a81-4eb0-ab66-1a2ef2b3c85c" />

pseudocode of code - Player Stats

```cs
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.InputSystem;

public class PlayerStats : MonoBehaviour
{
    private GameObject TestSpawnLocation;
    public Vector2 lastRestLocation;

    [Header("UI")]
    public bool UIOpen;

    [Header("Health")]
    public float CurrentHealth;
    public float maxHealth;
    public float tempHealth = 0;

    public bool interacting;
    private bool ableToInteract = true;

    [Header("Inventory")]
    public InventoryObject inventory;

    public int worldWideCurrency;
    public int worldWideMaxCurrency;

    public int[] LocalCurrency = new int[2];
    public int localCurrencyMax;

    [Header("Combat")]
    public AttackArea attackArea;
    public float attackOfSet;
    public int damage;
    private bool AbleToAttack = true;

    public bool AbleToMove = true;
    public bool currentlyDead = false;
    public bool IsResting;

    [Header("Focus")]
    public float focusAmount;
    public float MaxFocus = 100;
    public int focusOnHit = 10;

    public float FocusTaken = 70;
    public int HealingAmount;
    public bool AbilityReady = false;

    [Header("Shell")]
    public ShellDesigns CurrentShell;
    public ShellDesigns[] ShellsUnlocked;

    private Vector2 m_moveAmt;
    private Rigidbody2D m_rigidbodyb;

```

All the variables are placed in the same space with headers to separate them in the inspector

```cs
private void Awake()
{
    m_rigidbodyb = GetComponent<Rigidbody2D>();

    TestSpawnLocation = GameObject.FindGameObjectWithTag("TestUsage");
    if (TestSpawnLocation != null)
    {
        this.transform.position = TestSpawnLocation.transform.position;
    }
    else
    {
        this.transform.position = lastRestLocation;
    }
}
public void Start()
{
    CurrentHealth = maxHealth;
}
```

Gets all the objects and private variables I also used the find first gameobject with tag to make it quick to test the information

```cs
public void Focus(InputAction.CallbackContext context)
{
    if(focusAmount >= 75)
    {
        if(CurrentHealth + HealingAmount > maxHealth)
        {
            CurrentHealth = maxHealth;
        }
        else
        {
            CurrentHealth += HealingAmount;
        }
        PlayerManager.instance.LoadMasks();
        PlayerManager.instance.LoadFocus();
    }
}
public void Interact(InputAction.CallbackContext context)
{
    if (ableToInteract == true)
    {
        interacting = context.ReadValueAsButton();
    }
}
public void Direction(InputAction.CallbackContext context)
{
    if (!currentlyDead)
    {
        m_moveAmt = context.ReadValue<Vector2>();
        Direction();
    }
}
```

these comprise of inputs from the player using the new input system which uses unity events via the use of callbackcontext which just makes it more reconfigurable for keybinds.
 
```cs
public void OpenMap(InputAction.CallbackContext context)
{
    if (!UIOpen)
    {
        UIOpen = true;
        PlayerManager.instance.Map();
        AbleToMove = false;
    }
    else
    {
        UIOpen = false;
        PlayerManager.instance.CloseUI();
        AbleToMove = true;
    }
}
public void CharacterMenuBTN(InputAction.CallbackContext context)
{
    if (!UIOpen)
    {
        UIOpen = true;
        PlayerManager.instance.CharacterMenu();
        AbleToMove = false;
    }
    else
    {
        UIOpen = false;
        PlayerManager.instance.CloseUI();
        AbleToMove = true;
    }

}
public void OpenMenu(InputAction.CallbackContext context)
{
    PlayerManager.instance.Menu(this.gameObject);
    AbleToMove = false;
}
```

these lines of code primarily are used to display UI as required while also making the inputs be multifunctional to reduce for amount of keybind overall required which is essential for controller and arcade implementation

```cs
public void Direction()
{
    if (m_moveAmt.x != 0 && m_moveAmt.y != 0) // Diagonals
    {
        attackArea.transform.localPosition = new Vector3(attackOfSet * m_moveAmt.x, attackOfSet * m_moveAmt.y);

        if(m_moveAmt.x > 0) // 
        {
            this.transform.rotation = new Quaternion(this.transform.rotation.x, 0, this.transform.rotation.z, 0);
        }
        if(m_moveAmt.x < 0)
        {
            this.transform.rotation = new Quaternion(this.transform.rotation.x, 180, this.transform.rotation.z, 0);
        }
    }
    else if (m_moveAmt.x == 0 && m_moveAmt.y != 0) /// Looking Up
    {
        //attackArea.transform.localPosition = new Vector3(0, attackOfSet);

        attackArea.transform.localPosition = new Vector3(0, attackOfSet * m_moveAmt.y);
    }
    else // Looking strait Forward
    {
        attackArea.transform.localPosition = new Vector3(attackOfSet, 0);
    }

    if (m_moveAmt.x > 0 && m_moveAmt.y == 0) // Looking Right
    {
        this.transform.rotation = new Quaternion(this.transform.rotation.x, 0, this.transform.rotation.z, 0);
    }
    else if (m_moveAmt.x < 0 && m_moveAmt.y == 0) // Looking Left
    {
        this.transform.rotation = new Quaternion(this.transform.rotation.x, 180, this.transform.rotation.z, 0);
    }
}
public void Interacted()
{
    interacting = false;
    ableToInteract = false;
    StartCoroutine(WaitReact());
}
```

```cs

    public void Bind(InputAction.CallbackContext context)
    {
        if (context.started)
        {
            Debug.Log("started");
        }
        if (context.performed)
        {
            Debug.Log("Held");

            if (AbilityReady)
            {
                if (CurrentHealth + HealingAmount >= maxHealth)
                {
                    CurrentHealth = maxHealth;
                }
                else
                {
                    CurrentHealth += maxHealth;
                }

                focusAmount -= FocusTaken;

                PlayerManager.instance.LoadMasks();
                PlayerManager.instance.LoadFocus();
            }
            else
            {
                Debug.Log("Not Enough Focus");
            }
        }
    }


    public void PickUpItem(GameObject objectToPickUp)
    {
        GroundItem GroundObject = objectToPickUp.GetComponent<GroundItem>();

        var item = GroundObject.gameObject.GetComponent<GroundItem>();

        // Keiran testing

        if (item.Item.IsCurrency)
        {
            if (item.Item.Id == 0)
            {
                if (GroundObject.amount + worldWideCurrency <= worldWideMaxCurrency)
                {
                    worldWideCurrency += GroundObject.amount;
                    Destroy(objectToPickUp.gameObject);
                }
                else if (1 + worldWideCurrency < worldWideMaxCurrency)
                {
                    int count = 0;
                    for (int i = 1; i < GroundObject.amount; i++)
                    {
                        if (worldWideCurrency + 1 * i < worldWideMaxCurrency)
                        {
                            count++;
                        }
                        else
                        {
                            break;
                        }
                    }  // this just counts how many be added to the inventory 

                    worldWideCurrency += count;
                    GroundObject.gameObject.GetComponent<GroundItem>().amount = GroundObject.amount - count;
                }
            }
            else
            {
                LocalCurrency[0] += GroundObject.amount;


                if (GroundObject.amount + LocalCurrency[0] <= localCurrencyMax)
                {
                    LocalCurrency[0] += GroundObject.amount;
                }
                else if (1 + LocalCurrency[0] < localCurrencyMax)
                {
                    int count = 0;
                    for (int i = 1; i < GroundObject.amount; i++)
                    {
                        if (LocalCurrency[0] + 1 * i < localCurrencyMax)
                        {
                            count++;
                        }
                        else
                        {
                            break;
                        }
                    }  // this just counts how many be added to the inventory 

                    LocalCurrency[0] += count;
                    GroundObject.gameObject.GetComponent<GroundItem>().amount = GroundObject.amount - count;
                }
            }
        }
        else
        {
            // other types of object to add to character
        }
    }
```

Functional aspects of the already mentioned scripts shown above. these primarily use the players inputs to show the direction by manipulating the sprite using the rotation as well as changing the location of the area for the attack area for the combat

this also shows the area to interact which is primarily used by other scripts to allow for the all player inputs be centralised on the player which was vital due to the multiplayer aspects.

```cs
public void DealDamage(InputAction.CallbackContext context)
{
    
    List<GameObject> attackAreaObject = this.GetComponentInChildren<AttackArea>().Attackobject;

    for (int i = 0; i < attackAreaObject.Count; i++)
    {
        if (attackAreaObject[i].transform.GetComponent<Enemies>())
        {
            if (AbleToAttack)
            {
                attackAreaObject[i].transform.GetComponent<Enemies>().TakeDamage(damage);

                // Soul Focus
                if(focusAmount + focusOnHit >= MaxFocus)
                {
                    focusAmount = MaxFocus;
                }
                else
                {
                    focusAmount += focusOnHit;
                }

                if (focusAmount >= FocusTaken)
                {
                    AbilityReady = true;
                }
                PlayerManager.instance.LoadFocus();

                //Reset Attacks
                AbleToAttack = false;
                StartCoroutine(WaitAttack());
            }
        }
        else if (attackAreaObject[i].transform.GetComponent<BreakableWall>())
        {
            if (AbleToAttack)
            {
                attackAreaObject[i].transform.GetComponent<BreakableWall>().TakeDamage();
                AbleToAttack = false;
                StartCoroutine(WaitAttack());
            }
        }
        else if (attackAreaObject[i].transform.GetComponent<InteractableBase>())
        {
            if (AbleToAttack && attackAreaObject[i].transform.GetComponent<InteractableBase>().hitToInteract)
            {
                attackAreaObject[i].transform.GetComponent<InteractableBase>().Interact();
                AbleToAttack = false;
                StartCoroutine(WaitAttack());
            }
        }
        else if (attackAreaObject[i].transform.GetComponent<HitLever>())
        {
            if (AbleToAttack)
            {
                attackAreaObject[i].transform.GetComponent<HitLever>().Interact();
                AbleToAttack = false;
                StartCoroutine(WaitAttack());
            }
        }
    }

    StartCoroutine(AttackAn());
}
public void TakeDamage(float damage)
{
    Debug.Log("Take Damage");
    if (tempHealth > 0)
    {
        if(tempHealth - damage < 0)
        {
            Debug.Log("spillover");
            float tempint = damage - tempHealth;

            tempHealth = 0;
            Debug.Log(damage + " = " + tempint);
            damage = tempint;
        }
        else if(tempHealth - damage == 0)
        {
            tempHealth = 0;
            damage = 0;
        }
        else
        {
            Debug.Log("tempHealth Damage");

            float tempint = tempHealth - damage;

            tempHealth -= tempint;
            damage = 0;
        }
    }

    if (CurrentHealth - damage > 0)
    {
        CurrentHealth -= damage;
        PlayerManager.instance.LoadMasks();
    }
    else
    {
        CurrentHealth = 0;
        PlayerManager.instance.LoadMasks();
        Die();
    }
}
private void Die()
{
    currentlyDead = true;
    this.GetComponent<SpriteRenderer>().color = Color.black;
    Debug.Log("Death Animation");

    StartCoroutine(DeathCo());
}
```

Combat focused this second constrains the use of the before mentioned use of the input system using callbackcontext to make the input be easy to implement. 

while also using the inheritance system built into unity to make it possible to easily check if anything in the hit area has the enemy base script to see if it should be attacked while also making it capable to hit other objects with scripts to use there functionality in a similar manor using inheritance.

damage uses the popularised game mechanic of temporary hp meaning unable to be returned by normal mechanics able to the player while also using this as a possibility to express the ability to overspill to deal more damage to the base health if the damage is over the temp hp amount which at the current time of typing this is still in testing as shown by the debug statements while also using the coroutines shown later to display other aspects like the death animation and respawning

this also contains the bind ability that allows the player to heal using a integer  variable to limit the uses of this to stop the player from eternally healing

```cs
IEnumerator WaitReact()
{
    yield return new WaitForSeconds(.3f);

    ableToInteract = true;
}
IEnumerator WaitAttack()
{
    yield return new WaitForSeconds(.3f);

    AbleToAttack = true;
}
IEnumerator DeathCo()
{
    yield return new WaitForSeconds(2);

    currentlyDead = false;

    CurrentHealth = maxHealth;
    this.transform.position = lastRestLocation;

    this.GetComponent<SpriteRenderer>().color = Color.white;
    PlayerManager.instance.LoadMasks();
}
IEnumerator AttackAn()
{
    attackArea.AttackShow.SetActive(true);
    yield return new WaitForSeconds(0.3f);
    attackArea.AttackShow.SetActive(false);
}
```

Coroutines through IEnumerator. which means the code can be set to happen after a point beyond the next frame making it more easily to make more complex systems like the visual of death then respawning after a set time in this case after yield return new by using wait for seconds to allow the separation of the actions required 

Flow Chart
<img width="791" height="1690" alt="image" src="https://github.com/user-attachments/assets/d7cc988b-b496-4a0b-86fc-cb0588e36a7b" />


pseudocode of code - Camera Movement

```cs
using UnityEngine;

public class FlowCamera : MonoBehaviour
{
    public string currentAreaName;
    public Camera cam => this.GetComponentInChildren<Camera>();

    public GameObject player;
    public Vector2 Roomspace;
    public Vector2 locationsSpace;
    public Vector3 roomOfset;

    public float CameraMoveSpeed;

    public Vector3 target;

    public bool limmitNorth;
    public bool limmitEast;
    public bool limmitSouth;
    public bool limmitWest;
```

once again I placed all the variables at the top of the script to make them easy to find

```cs
    private void FixedUpdate()
    {
        if (player != null)
        {
            if (player.transform.position != this.transform.position)
            {
                var playpos = player.transform.position;

                float inputX = playpos.x;
                float inputY = playpos.y;

                if (playpos.x > locationsSpace.x + roomOfset.x)
                {
                    inputX = locationsSpace.x + roomOfset.x;
                }
                else if (playpos.x < -locationsSpace.x + roomOfset.x)
                {
                    inputX = -locationsSpace.x + roomOfset.x;
                }
                else
                {
                    inputX = playpos.x;
                }

                if (playpos.y > locationsSpace.y + roomOfset.y)
                {
                    inputY = locationsSpace.y + roomOfset.y;
                }
                else if (playpos.y < -locationsSpace.y + roomOfset.y)
                {
                    inputY = -locationsSpace.y + roomOfset.y;
                }
                else
                {
                    inputY = playpos.y;
                }

                this.transform.position = Vector3.Lerp(this.transform.position, new Vector3(inputX, inputY, playpos.z), CameraMoveSpeed * Time.deltaTime);
            }
        }
        else
        {
            var midPointLocation = target;

            float inputX = midPointLocation.x;
            float inputY = midPointLocation.y;

            if (midPointLocation.x > locationsSpace.x + roomOfset.x)
            {
                inputX = locationsSpace.x + roomOfset.x;
            }
            else if (midPointLocation.x < -locationsSpace.x + roomOfset.x)
            {
                inputX = -locationsSpace.x + roomOfset.x;
            }
            else
            {
                inputX = midPointLocation.x;
            }

            if (midPointLocation.y > locationsSpace.y + roomOfset.y)
            {
                inputY = locationsSpace.y + roomOfset.y;
            }
            else if (midPointLocation.y < -locationsSpace.y + roomOfset.y)
            {
                inputY = -locationsSpace.y + roomOfset.y;
            }
            else
            {
                inputY = midPointLocation.y;
            }

            this.transform.position = Vector3.Lerp(this.transform.position, new Vector3(inputX, inputY, midPointLocation.z), CameraMoveSpeed * Time.deltaTime);
        }
    }
```

Moving camera is sets by void fixed update which allows the camera to move over the course of the frames using a lerp to make the movement smooth to follow the player

```cs
public void ChangeState(bool NewState, Rect Size)
{
    if (NewState)
    {
        cam.enabled = true;
        cam.rect = Size;
    }
    else
    {
        cam.enabled = false;
        cam.rect = new Rect(0, 1, 1, 1);
    }
}

public void EnteringNewArea(string area)
{
    currentAreaName = area;

    PlayerManager.instance.EnteringNewArea(currentAreaName);
} 
```

the change state function is used for being a multiplayer camera this is activated by the camera manager while the entering new area function uses the player manager to set the name for it to use

Room Directors

```cs
using UnityEngine;

[RequireComponent(typeof(BoxCollider2D))]
public class CameraLimiter : MonoBehaviour
{
    [Header("LocationDetails")]
    public string AreaName;

    [Header("Direction Exemption")]
    public bool north;
    public bool east;
    public bool south;
    public bool west;

    [Header("Size Of Space")]
    public Vector2 sizeCapasity;
    public Vector3 areaOfset;

    public void OnTriggerEnter2D(Collider2D other)
    {
        if (other.GetComponent<PlayerMovement>())
        {
            
            FlowCamera holder = other.GetComponent<PlayerMovement>().CurrentCamera;
            
            if (holder.GetComponentInChildren<Camera>() != null && holder.transform.GetChild(0).CompareTag("MainCamera"))
            {
                var flowcamholder = holder.GetComponent<FlowCamera>();

                EnteringArea(flowcamholder);
            }
        }
    }
```

on trigger enter allows the players to be detected as they enter the area this also sets the flow camera so i can add the area to the location text

```cs

    public void EnteringArea(FlowCamera flowcamholder)
    {
        //Decides if the screen needs to be shown
        if (flowcamholder.currentAreaName != AreaName)
        {
            flowcamholder.EnteringNewArea(AreaName);
        }
        else
        {
            flowcamholder.currentAreaName = AreaName;
        }

        flowcamholder.locationsSpace = sizeCapasity;
        flowcamholder.roomOfset = areaOfset;

        flowcamholder.limmitNorth = north;
        flowcamholder.limmitEast = east;
        flowcamholder.limmitSouth = south;
        flowcamholder.limmitWest = west;
    }
}
```

this uses sends info to camera to where it can move and where it is unable to move to.


Flow Chart

pseudocode of code - Enemy AI

```cs
using System;
using System.Collections.Generic;
using UnityEngine;

public enum AttackDirection
{
    Horizontal,
    Vierical,
    Diagonals,
    DiagonalUpwardsOnly,
    DiagonalDownwardsOnly,
    SurroundingArea
}
public enum AttackType
{
    Melee,                  // attack at a close range
    RangedThrown,           // range with a arc
    RangedShot,             // range with a direct shot
    SarroundingArea,        // damages nearby players
    Emmiting,               // used for calling in stuff like spikes in the ground
    summoning,              // calling in other enemies mainly used by bosses
}

public class Enemies : MonoBehaviour
{
    [Header("basic Info")]
    public string EnemyName;
    [TextArea(15, 20)]
    public string description;

    public int id;
    public Sprite EnemySprite;

    //[Header("Animaton in sprite")]
    //public anim holds the animator

    [Header("health")]
    public int currentHealth;
    public int maxHealth;
    public bool Sheild;

    [Header("Combat Stats")]
    public int amountOfAttacks;

    public float attackSpeed;

    public AttacksSlots[] attacksPossible;

    [Header("Movement")]
    public GameObject TargetGO;
    public List<GameObject> Players;
    public float distToPoint;
    public float speed;

```

I created Enums to allow the level designers to show the attacks required. this also includes variables using headers to separate the variables for ease of use

```cs
public void ClosesestPlayer()
{
    float TempPlayerDistances = 1000000000;
    if (Players.Count > 0)
    {
        distToPoint = Vector2.Distance(transform.position, Players[0].transform.position);
        TargetGO = Players[0];
    }
    else
    {
        Debug.Log("player more");
        distToPoint = Vector2.Distance(transform.position, Players[0].transform.position);
        TargetGO = Players[0];
        for (int i = 0; i < Players.Count; i++)
        {
            TempPlayerDistances = Vector2.Distance(transform.position, Players[i].transform.position);
            if (TempPlayerDistances < distToPoint)
            {
                distToPoint = TempPlayerDistances;
                TargetGO = Players[i];
            }
            if (TempPlayerDistances == distToPoint)
            {
                Debug.Log("Same");
            }
        }
    }
}
```

Closest player function allows the enemy to find the closest player so they can focus on them to attack this is primarily to stop single locking where the enemy focuses on one target and doesn't 

```cs

    public virtual void TakeDamage(int Damage)
    {
        if (currentHealth - Damage <= 0)
        {
            currentHealth -= Damage;
            Die();
        }
        else
        {
            currentHealth -= Damage;
        }
    }

    public virtual void Die()
    {
        this.gameObject.SetActive(false);
    }
}
```

these are the damaged base parts of the enemy which allows for the defeat of enemies while also using the virtual modifier to allow inherited enemies can customise there damage and death for example the area enemy drop currency when they die 

```cs
public class Attacklist
{
    public string Name;
    public string Description;
    public int Id;
    public Sprite ImageSprite;

    public int healthCurrent;
    public int healthMax;
    public bool Sheild;

    public int amountOfAttacks;

    public float attackSpeed;
    public float attackRange;

    public AttacksSlots[] AttacksPossible;

    public Attacklist(Enemies enemy)
    {
        Name = enemy.EnemyName;
        Description = enemy.description;
        Id = enemy.id;
        ImageSprite = enemy.EnemySprite;

        healthCurrent = enemy.currentHealth;
        healthMax = enemy.maxHealth;
        Sheild = enemy.Sheild;

        amountOfAttacks = enemy.amountOfAttacks;
        attackSpeed = enemy.attackSpeed;
        AttacksPossible = enemy.attacksPossible;

        AttacksPossible = new AttacksSlots[AttacksPossible.Length];
    }
}
```

showing attack list this makes it so the attack slots appear in the inspector so any level designers can easily change mechanics of the player

```cs

[Serializable]
public class AttacksSlots
{
    public AttackDirection direction;
    public AttackType attackType;
    public GameObject prefab;

    public float AttackRange;

    public int attackDamageMin;
    public int attackDamageMax;
}
```

Creating Attacks Slots I used a class to make it into a separate variable which allows for the quick production of attacks later on

Flow Chart
