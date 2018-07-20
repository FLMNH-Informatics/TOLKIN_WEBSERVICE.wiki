
<pre class="brush: java">package edu.ufl.flmnh.db;

import java.io.Serializable;
import java.util.Date;
import java.util.UUID;

import javax.persistence.Column;
import javax.persistence.Entity;
import javax.persistence.Id;
import javax.persistence.Table;

import org.hibernate.annotations.Type;

@Entity
@Table(name = "sessions")
public class WebServiceSession implements Serializable {

	private static final long serialVersionUID = -1087077839483529571L;

	public WebServiceSession() { }

	//Attributes
	@Id
	@Column(name = "token" , columnDefinition = "uuid" , nullable = false)
	@Type(type = "edu.ufl.flmnh.db.UUIDUserType")
	private UUID token;

	@Column(name = "owner" , nullable = false)
	private String owner;

	@Column(name = "starting_time" , nullable = false)
	private Date startingTime;

	//Getters&amp;Setters
	public UUID getToken() { return token; }
	public void setToken(UUID token) { this.token = token; }

	public String getOwner() { return owner; }
	public void setOwner(String owner) { this.owner = owner; }

	public Date getStartingTime() { return startingTime; }
	public void setStartingTime(Date time) { this.startingTime = time; }

}
</pre>
