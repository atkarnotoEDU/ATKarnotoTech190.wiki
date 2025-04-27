Body of code causing rigidbody detection error:
{
    // assuming this script is in the object you want to bounce
    Rigidbody rb = GetComponent<Rigidbody>();
    Vector3 currentVel = rb.linearVelocity;
    // there could be multiple contact points but i'm just gonna take the first one
    ContactPoint2D contactPoint = collision.GetContact(0);
    Vector2 collisionNormal = contactPoint.normal;
    Vector2 reflectedVel = Vector2.Reflect(currentVel, collisionNormal);
    rb.linearVelocity = reflectedVel;
}
 Initially helped the puck keep the bounce effect after resetting from a goal scored.