
<pre class="brush: java">package edu.ufl.flmnh.db;

import java.util.UUID;
import java.util.Date;

import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.hibernate.Transaction;

import edu.ufl.flmnh.db.Actor.ActorStatus;
import edu.ufl.flmnh.db.Workflow.Director;
import edu.ufl.flmnh.db.Workflow.WorkflowStatus;

public class Test {

	public static void main(String[] args) {
		SessionFactory fac = HibernateUtil.getSessionFactory();
		Session session = fac.getCurrentSession();
		Transaction transaction = session.beginTransaction();

		Workflow wf = new Workflow();
		wf.setContent("example workflow");
		wf.setStatus(WorkflowStatus.NOT_STARTED);
		wf.setDirector(Director.DDF);
		Actor a = new Actor();
		a.setName("raxml1");
		a.setStatus(ActorStatus.NOT_STARTED);
		a.setWorkflow(wf);
		WebServiceSession s = new WebServiceSession();
		s.setOwner("zhj");
		s.setToken(UUID.randomUUID());
		s.setStartingTime(new Date());
		session.save(wf);
		session.save(a);
		session.save(s);
		transaction.commit();
		System.out.println("record inserted!");
		//session.close();
	}
}
</pre>
